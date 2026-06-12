# Research: sources/linux/sound/soc/sof/intel/byt.c

## Purpose
This file implements SOF ACPI support for Baytrail, Braswell, and Cherrytrail. It supplies ACPI probe glue, debug mappings, suspend/resume/remove behavior, platform operation tables, chip descriptors, ACPI device descriptors, and the platform driver.

## Important APIs/Data Structures
Important objects include `byt_debugfs`, `cht_debugfs`, `sof_byt_ops`, `sof_cht_ops`, `byt_chip_info`, `cht_chip_info`, `sof_acpi_baytrail_desc`, `sof_acpi_baytrailcr_desc`, `sof_acpi_cherrytrail_desc`, and `sof_baytrail_match`. The key platform helper is `byt_acpi_probe()`, supported by `byt_reset_dsp_disable_int`, `byt_suspend`, `byt_resume`, and `byt_remove`.

## Control Flow
ACPI probe first checks whether Intel DSP driver selection permits SOF. It then selects the normal Baytrail descriptor or the Baytrail-CR descriptor based on the platform quirk and calls `sof_acpi_probe()`. The SOF probe maps the LPE BAR, optionally maps IMR if BIOS provided a valid address, registers the Atom IPC IRQ, enables BUSY interrupts while masking DONE interrupts, sets the DSP mailbox offset, and returns to SOF core initialization.

## Dependencies
The file uses Atom common callbacks from `atom.c`, Atom offsets from `atom.h`, SHIM register definitions, ACPI machine tables for Baytrail and Cherrytrail, Intel DSP driver selection, ACPI SOF platform helpers, and Baytrail CR quirk detection.

## Integration Points
The operation tables plug Atom shared functions into SOF core operations. Baytrail exposes three SSP DAIs while Cherrytrail can expose six. The ACPI descriptors define firmware and topology filenames such as `sof-byt.ri`, `sof-cht.ri`, and nocodec topologies.

## Risks
The code must handle BIOSes that leave IMR unmapped or set to sentinel values. Baytrail-CR uses a different IRQ index and topology path behavior, so descriptor selection is important. DMA is constrained to 31 bits. Interrupt masks must be restored correctly on resume or IPC can stall.

## Test/Build Signals
Build coverage requires `CONFIG_SND_SOC_SOF_BAYTRAIL` and the Atom helper module. Runtime signals include ACPI matches for `80860F28` and `808622A8`, successful IRQ registration, valid LPE mapping, optional IMR handling, and correct DAI count for BYT versus CHT.
