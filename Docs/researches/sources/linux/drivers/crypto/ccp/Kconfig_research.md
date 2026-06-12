# Research: sources/linux/drivers/crypto/ccp/Kconfig

## Purpose
This Kconfig file defines the build-time feature matrix for the AMD Secure Processor and CCP driver stack. It controls whether the base SP driver, CCP engine support, crypto offload layer, PSP support, and debugfs exposure are compiled.

## Important APIs/Data Structures
- `config CRYPTO_DEV_CCP_DD`: top-level secure processor device-driver toggle.
- `config CRYPTO_DEV_SP_CCP`: enables the CCP hardware engine and selects `HW_RANDOM`, `DMA_ENGINE`, `CRYPTO_SHA1`, and `CRYPTO_SHA256`.
- `config CRYPTO_DEV_CCP_CRYPTO`: enables crypto-API offload modules and selects hash/skcipher/authenc/RSA support and AES library code.
- `config CRYPTO_DEV_SP_PSP`: enables PSP/SEV/TEE-related support on x86_64 with AMD IOMMU.
- `config CRYPTO_DEV_CCP_DEBUGFS`: enables debugfs internals for CCP devices.

## Control Flow
There is no runtime control flow; this file defines dependency and selection flow for Kbuild. The intended chain is:
1. Enable `CRYPTO_DEV_CCP_DD`.
2. Optionally include `CRYPTO_DEV_SP_CCP` for the hardware accelerator path.
3. Optionally include `CRYPTO_DEV_CCP_CRYPTO` to expose Linux crypto API algorithms.
4. Optionally include PSP and debugfs features.

## Dependencies
- Kernel Kconfig symbols such as `CPU_SUP_AMD`, `ARM64`, `DMADEVICES`, `X86_64`, `AMD_IOMMU`, and `PCI_TSM`.
- Downstream Makefile objects depend on these symbols being set coherently.

## Integration Points
- Drives object inclusion in `drivers/crypto/ccp/Makefile`.
- Selects subsystems that CCP code assumes exist, especially DMAengine and hardware RNG support.
- Determines whether optional code such as `ccp-debugfs.c` and `ccp-crypto-main.c` participates in the build.

## Risks
- Misconfigured dependencies can compile only part of the stack, for example the base device driver without crypto registration.
- `CRYPTO_DEV_SP_CCP` forcibly selects some crypto primitives, so enabling it changes broader kernel feature composition.
- PSP support is platform-specific and excluded on unsupported architectures, which can surprise integrators expecting uniform builds.

## Test/Build Signals
- Build signals are explicit: each option names the resulting module (`ccp` or `ccp_crypto`) and documents dependency gates.
- Good validation is a matrix build covering base CCP only, CCP plus crypto, and CCP plus debugfs.
