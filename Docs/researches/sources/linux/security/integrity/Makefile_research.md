# Research: sources/linux/security/integrity/Makefile

## Purpose
This Makefile composes the top-level integrity object and wires optional shared integrity components plus IMA/EVM subdirectories according to Kconfig symbols.

## Important APIs/data structures
- `obj-$(CONFIG_INTEGRITY) += integrity.o` builds the shared integrity object.
- `integrity-y := iint.o` always includes the shared integrity securityfs/key-loading support.
- Conditional object fragments add audit, digital-signature, asymmetric-signature, platform-certificate, machine-keyring, and EFI secure boot support.
- `obj-$(CONFIG_IMA) += ima/` and `obj-$(CONFIG_EVM) += evm/` descend into subsystem builds.

## Control flow
Kbuild aggregates selected `.o` files into `integrity.o`, then builds IMA and EVM directories when enabled. A comment notes that relative ordering of `ima/` and `evm/` affects the relative order of the IMA and EVM LSMs.

## Dependencies
The Makefile depends entirely on Kconfig symbols from `security/integrity/Kconfig`, `ima/Kconfig`, `evm/Kconfig`, platform certificate options, and EFI/platform-specific key loading options.

## Integration points
The object list connects shared files such as `iint.c`, `digsig.c`, `digsig_asymmetric.c`, and `efi_secureboot.c` to subsystem code. The subdirectory order integrates with LSM initialization order.

## Risks
Ordering changes can affect IMA/EVM hook sequencing. Platform certificate loader selections share parser/handler objects across UEFI and POWER paths, so accidental omission can break trusted key population.

## Test/build signals
Kbuild should produce `integrity.o` with only selected feature objects. Configurations enabling IMA/EVM should descend into the matching subdirectories; EFI builds should include `efi_secureboot.o`.
