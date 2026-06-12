# Research: sources/linux/sound/soc/sof/intel/bdw.c

## Purpose
This file implements SOF support for Broadwell ACPI audio DSPs. It provides Broadwell-specific DSP power/reset, IPC interrupt handling, firmware mailbox access, debug dumping, ACPI probe, DAI definitions, and the platform driver registration.

## Important APIs/Data Structures
Key structures are `bdw_debugfs`, `bdw_dai`, `sof_bdw_ops`, `bdw_chip_info`, `sof_acpi_broadwell_desc`, and the ACPI match table containing `INT3438`. Important helpers include `bdw_set_dsp_D0`, `bdw_run`, `bdw_reset`, `bdw_irq_handler`, `bdw_irq_thread`, `bdw_send_msg`, `bdw_probe`, `bdw_machine_select`, and `bdw_set_mach_params`.

## Control Flow
Probe maps the LPE DSP BAR and PCI config BAR, registers a threaded IRQ, sets the DSP into D0, coerces DMA to 31 bits, and sets the firmware-ready mailbox offset. Power setup disables gating, enters PCI D0, configures clocks, stalls/resets the DSP, enables interrupts, clears IPC registers, and configures DMA mode. IRQ handling checks SHIM interrupt status, processes replies under the IPC lock, handles DSP-originated messages or panic, and acknowledges host/DSP sides.

## Dependencies
The file depends on SOF ACPI device support, SOF core mailbox/block helpers, Xtensa debug helpers, ACPI machine match tables, Intel DSP driver selection, and Broadwell SHIM/PCI register definitions from included headers.

## Integration Points
`sof_bdw_ops` is passed through `sof_acpi_broadwell_desc` into `sof_acpi_probe()`. The platform driver binds via ACPI and defers machine registration to SOF machine helpers. The file imports the SOF Xtensa and SOF ACPI namespaces.

## Risks
Broadwell has explicit Kconfig limitations around DMA and suspend/resume; this file reflects that with custom D0 and DMA setup. IPC panic handling computes the panic offset from one IPC register while testing another, so register semantics are critical. The 31-bit DMA mask is required by hardware and must not be relaxed accidentally.

## Test/Build Signals
Build coverage requires `CONFIG_SND_SOC_SOF_BROADWELL`. Runtime signals include ACPI match on `INT3438`, successful LPE/PCI ioremap, IRQ request, `bdw_set_dsp_D0()` completion, firmware loading through memcpy, and working SSP0/SSP1 DAI registration.
