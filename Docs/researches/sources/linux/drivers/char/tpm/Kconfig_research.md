# Research: sources/linux/drivers/char/tpm/Kconfig
## Purpose
This Kconfig file is the configuration entry point for the Linux TPM subsystem under `drivers/char/tpm`. It defines the main `TCG_TPM` menu, exposes user-visible driver selections for FIFO, CRB, vendor-specific, virtual, and transport-specific TPM implementations, and wires optional features such as hardware RNG support and TPM2 HMAC-protected bus traffic.

## Important APIs/Data Structures
- `menuconfig TCG_TPM` is the top-level feature gate for the entire directory.
- `config TCG_TPM2_HMAC` enables the optional TPM 2.0 authenticated/encrypted session path implemented later in `tpm2-sessions.c`.
- `config HW_RANDOM_TPM` gates the hwrng registration path used in `tpm-chip.c`.
- `config TCG_TIS_CORE`, `TCG_TIS`, `TCG_CRB`, `TCG_ATMEL`, `TCG_IBMVTPM`, `TCG_XEN`, `TCG_VTPM_PROXY`, `TCG_SVSM`, and related symbols determine which transport or vendor backends are compiled.
- `source "drivers/char/tpm/st33zp24/Kconfig"` delegates STMicroelectronics-specific options to the subdirectory Kconfig.

## Control Flow
Configuration begins with `TCG_TPM`; if it is disabled, none of the listed drivers or the aggregate `tpm` core object are built. When enabled, selected symbols trigger secondary dependencies and object inclusion through the corresponding Makefiles. The file also expresses feature relationships, for example selecting `TCG_TIS_CORE` from multiple bus-specific FIFO drivers and selecting crypto helpers for TPM2 HMAC support.

## Dependencies
- Depends heavily on Kconfig infrastructure, especially `depends on`, `select`, and `imply`.
- Pulls in ACPI, OF, I2C, SPI, TEE, Xen, and architecture-specific prerequisites depending on the driver.
- Selects crypto pieces needed by the runtime implementation, such as `CRYPTO_ECDH`, `CRYPTO_LIB_AESCFB`, and `CRYPTO_LIB_SHA256`.

## Integration Points
- Consumed directly by `drivers/char/tpm/Makefile` and `drivers/char/tpm/st33zp24/Makefile`, which map config symbols to objects.
- Controls whether optional source files in this subset are even compiled, for example `eventlog/acpi.c` via `CONFIG_ACPI` or `tpm_crb.c` via `CONFIG_TCG_CRB`.
- Shapes runtime behavior indirectly by enabling code paths in `tpm-chip.c`, `tpm2-sessions.c`, and transport drivers.

## Risks
- Incorrect `select` usage can force incompatible crypto or bus dependencies and produce hard-to-debug build or link problems.
- Help text still references legacy ecosystem details; if runtime behavior changes without Kconfig updates, users may enable mismatched combinations.
- The TPM2 HMAC option materially changes transport security and overhead; enabling it without understanding hardware compatibility could affect latency-sensitive systems.

## Test/Build Signals
- Build signals are the config symbol graph itself: successful builds require symbol combinations that satisfy all `depends on` and `select` constraints.
- The file indicates optional compilation of eventlog readers through `CONFIG_ACPI`, `CONFIG_EFI`, and `CONFIG_OF`.
- The presence of many transport-specific tristates implies broad `allyesconfig` or `allmodconfig` coverage is useful for compile validation.
