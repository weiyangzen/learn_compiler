# Research: sources/linux/sound/soc/sof/intel/tgl.c

## Purpose
This file defines Tiger Lake family HDA DSP operations and chip descriptors for Tiger Lake, Tiger Lake-H, Elkhart Lake, and Alder Lake-S class hardware. It adapts common HDA ops for IPC3 and IPC4 firmware modes.

## Important APIs/data structures
`tgl_dsp_debugfs` and `tgl_ipc4_dsp_debugfs` describe debugfs MMIO/debug regions. `tgl_dsp_core_get()` and `tgl_dsp_core_put()` handle primary-core and secondary-core power changes. `sof_tgl_ops` is initialized by `sof_tgl_ops_init()`. Chip descriptors `tgl_chip_info`, `tglh_chip_info`, `ehl_chip_info`, and `adls_chip_info` define core counts, IPC registers, SoundWire bases/callbacks, D0i3 offset, cold-loader hook, power management, hardware IP version, and platform strings.

## Control flow
`sof_tgl_ops_init()` copies common HDA ops, chooses IPC3 or IPC4 branches from `sdev->pdata->ipc_type`, installs IRQ thread, send-message, dump, debugfs, and power-state callbacks, configures IPC4 private data when needed, applies HDA DAI ops, sets post-firmware-run and boot callbacks, and assigns core get/put handlers. Runtime core get/put uses IPC PM ops for non-primary cores and HDA direct power/reset for the primary core.

## Dependencies
The file depends on SOF IPC4 private data, HDA common ops and IPC helpers, CNL/HDA register definitions through `hda.h`, SOF audio helpers, and ext manifest offsets.

## Integration points
PCI descriptors in the Tiger Lake binding file reference `sof_tgl_ops`, `sof_tgl_ops_init`, and these chip descriptors. The descriptors feed common HDA boot, SoundWire IRQ handling, IPC register access, power-down, interrupt disable, and code-loader initialization.

## Risks
The IPC3 and IPC4 branches differ substantially; incorrect `ipc_type` selection breaks IPC doorbells, dumps, and power transitions. IPC4 allocates `sdev->private`; allocation failure aborts initialization. Core power sequencing mixes firmware IPC PM ops and direct HDA primary-core control, so firmware PM support must match hardware state.

## Test/build signals
Build signals include successful HDA common and IPC4 references. Runtime signals include correct debug map selection for IPC3 versus IPC4, firmware boot via `hda_dsp_cl_boot_firmware_iccmax`, successful SoundWire enumeration, core power transitions, and valid IPC register interrupts.
