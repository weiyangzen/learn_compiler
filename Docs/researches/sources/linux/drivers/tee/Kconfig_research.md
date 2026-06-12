# Research: sources/linux/drivers/tee/Kconfig

## Purpose
This Kconfig file defines the generic Trusted Execution Environment subsystem option and includes provider-specific TEE driver menus. It controls whether the common TEE framework and related implementations can be built.

## Important APIs/data structures
The main symbol is `TEE`, a tristate menu option labeled "Trusted Execution Environment support". It depends on `HAVE_ARM_SMCCC || COMPILE_TEST || CPU_SUP_AMD` and selects `CRYPTO_LIB_SHA1`, `DMA_SHARED_BUFFER`, and `GENERIC_ALLOCATOR`. `TEE_DMABUF_HEAPS` is a bool enabled by default when TEE is enabled and `HAS_DMA && DMABUF_HEAPS` are available.

## Control flow
Kconfig presents the `TEE` menu. If enabled, it defines `TEE_DMABUF_HEAPS` and sources provider Kconfig files for OP-TEE, AMDTEE, ARM FF-A test TEE, and Qualcomm TEE. Disabled `TEE` hides the provider choices in this file.

## Dependencies
The file depends on architecture/platform capability symbols, crypto, DMA buffer, generic allocator, and provider Kconfig files in `drivers/tee/*/Kconfig`.

## Integration points
The `TEE` symbol drives `drivers/tee/Makefile`, which builds the common framework. Provider symbols included here, such as `AMDTEE`, drive provider subdirectory builds and source-level compile paths.

## Risks
Because `TEE` selects shared infrastructure, enabling it can pull in support code beyond a single provider. Provider Kconfig files are sourced only under `if TEE`, so a provider cannot be enabled independently through this path. `TEE_DMABUF_HEAPS` defaults to yes when possible, which may add heap integration whenever dependencies are met.

## Test/build signals
Configuration signals are visible in generated `.config`: `CONFIG_TEE`, optional `CONFIG_TEE_DMABUF_HEAPS`, and provider symbols. Build signals include common TEE objects being selected by the Makefile and provider menus appearing only when TEE is enabled.
