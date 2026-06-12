# Research: sources/linux/drivers/crypto/ccp/Makefile

## Purpose
This Makefile defines how the CCP/SP driver stack is assembled from object files under different kernel configuration combinations. It separates the base secure-processor device driver from the optional crypto-offload module.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_CCP_DD) += ccp.o`: top-level module aggregation.
- `ccp-objs := sp-dev.o sp-platform.o`: base SP device support always included in `ccp.o`.
- Conditional fragments for CCP engine support, PCI support, PSP support, debugfs, and TSM-specific SEV helpers.
- `obj-$(CONFIG_CRYPTO_DEV_CCP_CRYPTO) += ccp-crypto.o` with `ccp-crypto-objs` listing AES, CMAC, XTS, GCM, DES3, RSA, SHA, and main registration objects.

## Control Flow
Build control follows Kconfig symbols. When `CONFIG_CRYPTO_DEV_CCP_DD` is enabled, `ccp.o` is produced from the platform/core SP objects plus conditionally appended CCP/PSP/debugfs/PIC objects. When `CONFIG_CRYPTO_DEV_CCP_CRYPTO` is enabled, `ccp-crypto.o` is also produced as a separate module containing the crypto API adapters.

## Dependencies
- Entirely driven by the Kconfig symbols defined in `Kconfig`.
- Object names reflect implementation files in the same directory plus shared SP support files.

## Integration Points
- Couples `ccp-dev*.c`, `ccp-dmaengine.c`, and `ccp-debugfs.c` into the base `ccp` module.
- Couples `ccp-crypto-main.c` and the algorithm-specific files into `ccp-crypto`.
- Connects CCP and PSP support into a single secure-processor driver image when both are enabled.

## Risks
- The modular split means runtime functionality can be present without the crypto API front-end if only `ccp.o` is built.
- Conditional additions like `ccp-debugfs.o` and TSM helpers can subtly change symbol availability and teardown paths.
- Since `ccp-crypto.o` is separate, link errors can surface if shared headers drift from the base driver.

## Test/Build Signals
- Build signal: object aggregation lists make it clear which source files belong to each module.
- Validation should include builds with and without `CONFIG_CRYPTO_DEV_CCP_CRYPTO`, with and without `CONFIG_CRYPTO_DEV_CCP_DEBUGFS`, and on PCI/non-PCI paths.
