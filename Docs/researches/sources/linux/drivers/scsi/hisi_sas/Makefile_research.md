# Research: sources/linux/drivers/scsi/hisi_sas/Makefile

## Purpose
This Makefile maps HiSilicon SAS Kconfig symbols to object files.

## Important APIs/Data Structures
`obj-$(CONFIG_SCSI_HISI_SAS)` builds `hisi_sas_main.o`, `hisi_sas_v1_hw.o`, and `hisi_sas_v2_hw.o`. `obj-$(CONFIG_SCSI_HISI_SAS_PCI)` builds `hisi_sas_v3_hw.o`.

## Control Flow
When the base driver is enabled, the shared core and platform hardware versions are compiled. When PCI support is enabled, the v3 PCI hardware implementation is compiled in addition.

## Dependencies
It depends on Kbuild and the symbols declared in `Kconfig`.

## Integration Points
`hisi_sas_main.c` exports shared functions consumed by hardware-version files built from this Makefile. Hardware files provide `struct hisi_sas_hw` operation tables passed to probe.

## Risks
The base option always includes v1/v2 hardware files along with the shared core. Missing hardware objects or symbol export mismatches would break module linkage.

## Test/Build Signals
Expected build signal is successful object generation for enabled config combinations: base-only and base-plus-PCI.
