# Research: sources/linux/sound/soc/sof/intel/skl.c

## Purpose
This file defines Skylake/Kabylake cAVS 1.5 SOF HDA DSP operations and chip metadata. It adapts common HDA ops for IPC4-capable Skylake-style firmware layout and boot behavior.

## Important APIs/data structures
`skl_dsp_debugfs` exposes HDA, PP, and DSP MMIO regions. `skl_dsp_ipc_get_window_offset()` and `skl_dsp_ipc_get_mailbox_offset()` compute SRAM window and mailbox offsets from `SRAM_MEMORY_WINDOW_BASE`. `sof_skl_ops` is the exported mutable ops table initialized by `sof_skl_ops_init()`. `skl_chip_info` is the exported `struct sof_intel_dsp_desc` for cAVS 1.5.

## Control flow
`sof_skl_ops_init()` copies `sof_hda_common_ops`, customizes shutdown, allocates IPC4 private firmware data, sets the manifest header offset and mtrace type, installs mailbox/window callbacks, IPC4 IRQ thread and send-message callbacks, configures DAI ops, debug map, IPC dump, firmware boot function, and post-run hook. The descriptor then guides boot and IPC registers during runtime.

## Dependencies
The file depends on HDA core declarations in `hda.h`, IPC4 private structures, SOF audio/core ops, HDA IPC helpers, ext manifest definitions, and platform functions such as `hda_dsp_ipc4_irq_thread`, `hda_dsp_ipc4_send_msg`, and `hda_dsp_cl_boot_firmware_skl`.

## Integration points
The exported ops initializer is used by Skylake PCI descriptors. `skl_chip_info` integrates with common HDA code for core masks, IPC register locations, ROM status polling, power-down, and interrupt disable. The IPC4 private data connects firmware manifest parsing and memory tracing to the generic IPC4 layer.

## Risks
The ops table is global and mutated during initialization; concurrent or mixed-device assumptions would be unsafe if multiple variants needed different values simultaneously. Mailbox/window offsets are fixed for this generation and must match firmware. IPC4-only setup here requires the selected descriptor and Kconfig to agree.

## Test/build signals
Build signals include exported namespace resolution for HDA common symbols. Runtime signals include successful allocation of IPC4 private data, correct debugfs MMIO regions, IPC4 doorbell traffic through HDA registers, valid firmware manifest parsing with cAVS 1.5 offset, and successful Skylake code-loader boot.
