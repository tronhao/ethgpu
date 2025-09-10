# ETH GPU Vanity (ethgpu)

利用 GPU 扫描私钥空间，寻找满足特定“前缀/后缀/正则”的以太坊地址（Vanity Address）。提供 CUDA 与 OpenCL 两种后端，适合单机性能研究与离线生成。

> **重要声明**  
> - 本项目仅用于密码学与并行计算学习，不构成任何投资或安全承诺。  
> - 绝不上传、收集或回传私钥/助记词。请在**离线**环境使用，妥善保存密钥。  
> - 生成地址的私钥一旦泄露将造成资产损失，请自行承担风险。

---

## 特性
- 🚀 **GPU 加速**：CUDA / OpenCL 可选，多线程管线，批量试算。  
- 🎯 **多种匹配**：前缀、后缀、大小写 EIP-55 校验、通配/正则（可选）。  
- 💾 **断点续跑**：周期性保存进度与最佳样本。  
- 🔒 **离线优先**：不依赖外网，不包含自动更新/上报逻辑。  
- 🧪 **可复现实验**：固定随机种子、可导出统计信息（keys/s、命中率等）。

## 原理速览
以太坊地址为 `keccak256(pubkey)[12:]`（后 20 字节），展示建议采用 **EIP-55** 校验格式。Vanity 扫描即对随机私钥不断求解对应地址，判断是否匹配目标模式。

---

## 快速开始

### 运行环境
- **CUDA**：NVIDIA 驱动 + CUDA Toolkit 11.x/12.x  
- **OpenCL**：支持 OpenCL 1.2+ 的显卡/驱动（AMD/NVIDIA/Intel 皆可）  
- CMake 3.20+ / GCC/Clang / (Windows 可用 MSVC)

### 构建（示例）
```bash
# CUDA 版本
cmake -S . -B build -DENABLE_CUDA=ON
cmake --build build --config Release

# OpenCL 版本
cmake -S . -B build -DENABLE_OPENCL=ON
cmake --build build --config Release
