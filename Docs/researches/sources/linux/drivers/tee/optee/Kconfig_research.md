# Research: sources/linux/drivers/tee/optee/Kconfig

## Purpose
`Kconfig` exposes OP-TEE driver configuration symbols. It controls whether the OP-TEE TEE driver, optional insecure firmware image loading, and static protected-memory pool support are available.

## Important APIs/Data Structures
The symbols are `OPTEE`, `OPTEE_INSECURE_LOAD_IMAGE`, and `OPTEE_STATIC_PROTMEM_POOL`. `OPTEE` is a tristate depending on ARM SMCCC, MMU, and compatible RPMB state. `OPTEE_INSECURE_LOAD_IMAGE` is ARM64-only and gated by `OPTEE`. `OPTEE_STATIC_PROTMEM_POOL` is an internal bool enabled when I/O memory and TEE DMA-buf heaps are present.

## Control Flow
There is no runtime control flow. During Kconfig resolution, these symbols decide whether `drivers/tee/optee/Makefile` builds the OP-TEE object and whether conditional code in `smc_abi.c` includes image-loading and static protected-memory support.

## Dependencies
The file depends on Kconfig symbols `HAVE_ARM_SMCCC`, `MMU`, `RPMB`, `ARM64`, `HAS_IOMEM`, and `TEE_DMABUF_HEAPS`.

## Integration Points
The selected symbols feed the OP-TEE Makefile and compile-time `#ifdef` blocks in the OP-TEE source files, especially SMC firmware loading and protected-memory pool initialization.

## Risks
The insecure image loading option deliberately weakens the boot trust model and relies on matching Trusted Firmware for Arm support. Dependency mistakes can expose OP-TEE on unsupported architectures or hide protected-memory functionality when DMA-buf heaps are available.

## Test/Build Signals
Signals include `make menuconfig` visibility, allconfig builds, OP-TEE object inclusion when `CONFIG_OPTEE=y/m`, and conditional compilation coverage for `CONFIG_OPTEE_INSECURE_LOAD_IMAGE` and `CONFIG_OPTEE_STATIC_PROTMEM_POOL`.
