# Research: sources/linux/drivers/crypto/cavium/cpt/Kconfig

## Purpose
- Defines the configuration switches for the Cavium Thunder CPT driver family and its internal umbrella symbol.

## Important APIs/Data Structures
- `config CRYPTO_DEV_CPT` is the hidden tristate used as the subtree gate.
- `config CAVIUM_CPT` is the user-facing option for the actual driver, depending on `ARCH_THUNDER || COMPILE_TEST`, `PCI_MSI`, and `64BIT`, and selecting `CRYPTO_DEV_CPT`.

## Control Flow
- Build-time only: selecting `CAVIUM_CPT` enables the CPT PF and VF drivers through the subtree Makefiles.

## Dependencies
- Depends on Thunder or compile-test builds plus PCI MSI and 64-bit support.
- Does not directly select firmware loading even though the PF path calls `request_firmware()`, so broader kernel config still needs firmware support available.

## Integration Points
- Feeds directly into `drivers/crypto/cavium/Makefile` and `drivers/crypto/cavium/cpt/Makefile`.
- Controls whether both PF and VF modules are compiled and offered.

## Risks
- The hidden/public symbol split means downstream Kbuild logic depends on the select being preserved.
- Compile-test can validate syntax on non-Thunder platforms, but it does not validate the runtime firmware, PCI, or SR-IOV assumptions.

## Test/Build Signals
- Build signal: enabling `CAVIUM_CPT=m` should produce the PF and VF modules described by the local Makefile.
- Help text and dependency evaluation are the only “tests” encoded in this file.
