# Research: sources/linux/drivers/crypto/chelsio/Kconfig

## Purpose
This Kconfig entry declares the Chelsio crypto coprocessor driver build option and encodes the kernel configuration dependencies needed to compile the `chcr` driver for T6 adapters.

## Important APIs/Data Structures
- `config CRYPTO_DEV_CHELSIO`: tristate option controlling whether the driver is built in, built as a module, or omitted.
- Dependency and selected-symbol metadata:
  - `depends on CHELSIO_T4`
  - `select CRYPTO_LIB_AES`
  - `select CRYPTO_LIB_GF128MUL`
  - `select CRYPTO_LIB_SHA1`
  - `select CRYPTO_LIB_SHA256`
  - `select CRYPTO_LIB_SHA512`
  - `select CRYPTO_AUTHENC`
- Help text specifies module name `chcr`.

## Control Flow
- There is no runtime control flow here. Kconfig evaluation decides whether the make rules in the sibling `Makefile` become active.
- If the symbol is enabled as `m`, the kernel build produces module `chcr`; if `y`, objects are linked into the kernel image.

## Dependencies
- Depends on `CHELSIO_T4`, tying crypto offload support to the NIC platform driver family.
- Pulls in shared crypto library implementations required by the driver’s algorithms.

## Integration Points
- Drives `sources/linux/drivers/crypto/chelsio/Makefile`, which turns the symbol into `chcr.o` built from `chcr_core.o` and `chcr_algo.o`.
- Integrates with the kernel menuconfig/xconfig workflow rather than runtime driver logic.

## Risks
- Incorrect `select` lines can produce link failures or missing algorithm support at runtime.
- The dependency on `CHELSIO_T4` means the crypto driver cannot be enabled independently; configuration tooling must reflect that coupling clearly.

## Test/Build Signals
- Primary signal is configuration/build behavior: the symbol should appear only when `CHELSIO_T4` is enabled, and enabling it should pull in the listed crypto libraries.
- Module build verification should confirm the output module is named `chcr`.
- Runtime signal in this file is indirect and depends on the driver sources not included in this subset.
