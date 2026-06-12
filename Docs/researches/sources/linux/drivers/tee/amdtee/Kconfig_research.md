# Research: sources/linux/drivers/tee/amdtee/Kconfig

## Purpose
This Kconfig file defines the AMD Trusted Execution Environment provider option. It lets the generic TEE subsystem build AMD's TEE driver when required PSP/CCP crypto hardware support is present.

## Important APIs/data structures
The single symbol is `AMDTEE`, a tristate option labeled "AMD-TEE". It defaults to module (`m`) and depends on `CRYPTO_DEV_SP_PSP && CRYPTO_DEV_CCP_DD`.

## Control flow
The file is sourced under `if TEE` from `drivers/tee/Kconfig`. When the dependencies are satisfied, users can build AMDTEE built-in or as a module, with module as the default.

## Dependencies
Dependencies are the AMD Secure Processor PSP support and CCP device driver support. It also implicitly depends on the generic `TEE` menu being enabled because this Kconfig file is sourced only inside that block.

## Integration points
`CONFIG_AMDTEE` drives the top-level TEE Makefile's `amdtee/` subdirectory entry and the AMDTEE subdirectory Makefile's `amdtee.o` aggregate. Runtime integration with the generic TEE core is implemented in other AMDTEE sources outside this file.

## Risks
Defaulting to module can surprise builds that enable dependencies and TEE but do not expect AMDTEE modules. If PSP/CCP support is unavailable, AMDTEE is not selectable through normal configuration.

## Test/build signals
Configuration should show `CONFIG_AMDTEE=m` by default when `CONFIG_TEE`, `CONFIG_CRYPTO_DEV_SP_PSP`, and `CONFIG_CRYPTO_DEV_CCP_DD` are available. Build signal is recursion into `drivers/tee/amdtee/` and generation of `amdtee.o`.
