# Research: sources/linux/sound/soc/sof/intel/pci-tng.c

## Purpose
This file provides SOF PCI support for the Intel Tangier/Edison platform. It combines the PCI descriptor, a Tangier-specific probe routine, debugfs maps, machine matching, and the DSP ops table for the Atom HiFi endpoint style hardware.

## Important APIs/data structures
`sof_tng_machines` declares the ACPI machine match for `INT343A`. `tng_debugfs` describes DMAC, SSP, IRAM, DRAM, and SHIM MMIO regions exposed through debugfs. `tangier_pci_probe()` is the platform probe callback installed in `sof_tng_ops`. `sof_tng_ops` supplies reset/run, block and mailbox IO, IPC, machine registration, debug, PCM open/close, firmware loading, DAI driver, PCM hardware flags, and Xtensa arch ops. `tng_chip_info` describes a single-core Tangier DSP, and `tng_desc` connects the PCI device to firmware/topology defaults.

## Control flow
PCI matching selects `tng_desc` for `SST_TNG`, then `sof_pci_probe` enters the SOF core. The SOF core calls `tangier_pci_probe`, which obtains chip info, constrains DMA to 31 bits, maps the LPE BAR by subtracting `IRAM_OFFSET`, optionally maps IMR, registers the Atom IRQ handler/thread, masks DONE interrupts, and initializes the mailbox offset. Runtime IPC and stream operations then flow through `sof_tng_ops`.

## Dependencies
The file depends on `atom.h` for Atom DSP operations and DAI definitions, `shim.h` for Tangier register offsets and SHIM bits, SOF PCI/audio helpers, Linux PCI/DMA APIs, and Xtensa architecture ops imported by namespace.

## Integration points
It plugs Tangier hardware into generic SOF PCI discovery while bypassing the HDA stack used by newer Intel platforms. Debugfs region setup, mailbox IO, firmware memcpy loading, and Atom machine selection all integrate with the generic SOF core through the ops table.

## Risks
The LPE base calculation relies on the BAR representing IRAM and subtracting `IRAM_OFFSET`; wrong resource indexes break MMIO. DMA is limited to 31 bits, so buffer allocation assumptions must respect the coerced mask. Some BIOSes leave IMR unmapped, and the code intentionally ignores sentinel or zero bases. IRQ masking defaults only BUSY enabled, so interrupt polarity changes would be high risk.

## Test/build signals
Build requires the Intel Atom HiFi endpoint, Xtensa, and SOF PCI code to compile. Runtime success is visible through Tangier PCI probe, valid LPE mapping logs, IRQ registration, firmware `sof-byt.ri` load, `sof-byt.tplg` topology selection, and working debugfs regions.
