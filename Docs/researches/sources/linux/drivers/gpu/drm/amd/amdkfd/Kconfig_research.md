# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/Kconfig

## Purpose

This Kconfig file defines build-time options for the AMD KFD HSA kernel driver. It controls whether KFD is enabled, whether HMM-based shared virtual memory is enabled, and whether peer-to-peer AMD GPU communication support is enabled.

## Important APIs/Data Structures

- `config HSA_AMD` enables the HSA kernel driver for AMD GPU devices.
- `config HSA_AMD_SVM` enables the HMM-based shared virtual memory manager for unified and managed memory.
- `config HSA_AMD_P2P` enables AMD GPU peer-to-peer support over PCIe.
- `HSA_AMD` selects `HMM_MIRROR`, `MMU_NOTIFIER`, and `DRM_AMDGPU_USERPTR`.
- `HSA_AMD_SVM` depends on `HSA_AMD && DEVICE_PRIVATE` and also selects `HMM_MIRROR` and `MMU_NOTIFIER`.
- `HSA_AMD_P2P` depends on `HSA_AMD && PCI_P2PDMA`.

## Control Flow

- The configuration flow is dependency-driven. `HSA_AMD` can only be enabled with `DRM_AMDGPU` on supported 64-bit architectures.
- If `HSA_AMD` and `DEVICE_PRIVATE` are available, `HSA_AMD_SVM` defaults to enabled.
- P2P support is separately gated on PCI peer-to-peer DMA support.

## Dependencies

- Depends on AMDGPU DRM support and one of the listed 64-bit architectures: X86_64, ARM64, PPC64, 64-bit RISC-V, or 64-bit LoongArch.
- SVM depends on Linux HMM/device-private memory infrastructure.
- P2P depends on PCI P2PDMA infrastructure.

## Integration Points

- The AMDKFD `Makefile` uses `CONFIG_HSA_AMD_SVM` to add SVM and migration objects.
- `HSA_AMD` pulls in kernel memory-management hooks needed by KFD process address-space integration.
- User-space HSA/HIP stacks depend on these options being present for compute, unified memory, and P2P features.

## Risks

- Enabling SVM without matching hardware/runtime settings can leave page-fault-based management unavailable; the help text notes `amdgpu.noretry=0` for page-fault mode on most GFXv9 GPUs.
- P2P is constrained to compatible chipsets and large BAR mappings, so selecting the option does not guarantee runtime P2P availability.
- Architecture dependency changes can expose KFD to platforms without sufficient memory-management or PCI behavior coverage.

## Test/Build Signals

- Build signal: enabling `HSA_AMD` should include the AMDKFD object list in the AMDGPU build.
- Config signal: `HSA_AMD_SVM=y` should cause SVM and migration objects to be built.
- Runtime signal: HIP unified memory and managed memory should exercise SVM paths when the option and hardware support are present.
- Runtime P2P signal: multi-GPU transfers should use direct peer memory only on compatible systems with large BAR exposure.
