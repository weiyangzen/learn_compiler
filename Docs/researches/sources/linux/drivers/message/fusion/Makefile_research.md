# Research: sources/linux/drivers/message/fusion/Makefile

## Purpose
This Makefile builds the Fusion MPT driver family according to transport and feature Kconfig symbols. It composes shared base/SCSI-host objects with SPI, Fibre Channel, SAS, ioctl control, and LAN modules.

## Important APIs and Data Structures
- Optional debug compile flag `ccflags-y := -DMPT_DEBUG_VERBOSE` is present but commented out; Kconfig logging is expected to control normal debug behavior.
- `obj-$(CONFIG_FUSION_SPI) += mptbase.o mptscsih.o mptspi.o`
- `obj-$(CONFIG_FUSION_FC) += mptbase.o mptscsih.o mptfc.o`
- `obj-$(CONFIG_FUSION_SAS) += mptbase.o mptscsih.o mptsas.o`
- `obj-$(CONFIG_FUSION_CTL) += mptctl.o`
- `obj-$(CONFIG_FUSION_LAN) += mptlan.o`

## Control Flow
Kbuild expands each conditional object list based on the matching Kconfig symbol. Multiple selected transports each list the shared objects `mptbase.o` and `mptscsih.o`; Kbuild handles object inclusion for the build mode selected by each symbol.

## Dependencies
- Symbols are defined in `sources/linux/drivers/message/fusion/Kconfig`.
- The listed objects depend on Fusion headers, including the LSI MPI header set under `lsi/`.
- Transport selections depend on PCI/SCSI infrastructure according to Kconfig.

## Integration Points
- Invoked only when the parent `drivers/message/Makefile` descends into `fusion/` through `CONFIG_FUSION`.
- Maps transport-specific user choices to compiled modules or built-in objects.
- Shared objects represent common Fusion base and SCSI host logic used by SPI/FC/SAS transport front ends.

## Risks
- Shared objects listed under multiple transport symbols can complicate module composition when multiple transports are enabled with different built-in/module states.
- The commented debug flag can be re-enabled manually, potentially producing very verbose logs independent of Kconfig expectations.
- Control and LAN modules are separate from storage transports and need their dependencies to be consistent with selected base support.

## Test and Build Signals
- Build configurations should verify each selected symbol emits the expected object list.
- Multi-transport builds should be checked for duplicate-object or module-link issues.
- `CONFIG_FUSION_CTL=m` and `CONFIG_FUSION_LAN=m` should produce their standalone feature modules when dependencies are met.
