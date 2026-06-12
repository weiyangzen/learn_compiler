# Research: sources/linux/sound/soc/intel/catpt/device.c

## Purpose
`device.c` is the platform-driver entry point for Intel LPT/WPT CATPT AudioDSP devices. It performs ACPI matching, DSP-driver selection, MMIO/IRQ/DMA setup, first firmware boot, ASoC platform registration, board-machine registration, and system/runtime power management.

## Important APIs/Data Structures
Important functions include `catpt_acpi_probe()`, `catpt_acpi_remove()`, `catpt_probe_components()`, `catpt_do_suspend()`, `catpt_resume()`, and `catpt_register_board()`. Platform descriptors `lpt_desc` and `wpt_desc` are `struct catpt_spec` instances with firmware names (`intel/IntcSST1.bin`, `intel/IntcSST2.bin`), host offsets, SRAM masks, D3 bits, and PLL callbacks. ACPI IDs `INT33C8` and `INT3438` bind those specs.

## Control Flow
Probe checks `snd_intel_acpi_dsp_driver_probe()` and continues only when CATPT/SST is selected. It allocates `catpt_dev`, initializes common state, maps DSP and PCI BAR resources, coerces DMA to 31 bits, allocates a coherent Dx buffer, requests the threaded IRQ, and calls `catpt_probe_components()`. Component probing powers up the DSP, probes DW DMA, boots firmware, registers the ASoC component, enables runtime PM, and registers a matching board platform device. Suspend enters firmware D3, stalls the DSP, stores memdumps/module states/stream context, releases DMA, then powers down. Resume powers up, reboots firmware in restore mode, and replays SSP formats.

## Dependencies
This file uses ACPI, platform device, PCI power state bits, DMA mapping, runtime PM, IRQ registration, `sound/intel-dsp-config.h`, `sound/soc-acpi.h`, and local CATPT DSP/IPC helpers. It also creates tracepoints by defining `CREATE_TRACE_POINTS` before including `trace.h`.

## Integration Points
Machine selection uses `snd_soc_acpi_find_machine()` and registers a board platform device whose `mach_params.platform` is `"catpt-platform"`. PM integrates with `dev_pm_ops`, and the driver publishes sysfs attribute groups through `dev_groups = catpt_attr_groups`.

## Risks
Suspend intentionally returns success even when `catpt_do_suspend()` fails, relying on resume recovery. Resume skips firmware boot during module unload by probing the module owner state. Runtime PM must be enabled before child device creation, as noted by the `catpt_dai_pcm_new()` comment. Error unwinding must keep DSP power, DMAC state, ASoC component registration, and runtime PM balanced.

## Test/Build Signals
Build signals are successful platform-driver registration and ACPI device table export. Runtime signals include probe selecting CATPT only on matching hardware, `first fw boot` success, board registration success or clean no-machine handling, and suspend/resume restoring streams and SSP formats.
