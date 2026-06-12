# Research: sources/linux/sound/soc/sof/intel/mtl.c

## Purpose
This file implements Meteor Lake ACE1.0 SOF HDA DSP operations. It handles ACE IPC4 doorbells, interrupt enable/disable, DSP subsystem and primary-core power sequencing, firmware code-loader initialization, debug dumps, mailbox/window offsets, and platform descriptors for MTL and ARL-S.

## Important APIs and Data Structures
- `sof_mtl_set_ops()` fills a caller-provided `snd_sof_dsp_ops` with MTL-specific IPC4, debug, boot, power, and DAI callbacks.
- `mtl_dsp_check_ipc_irq()` and `mtl_dsp_check_sdw_irq()` read the interrupt IP pointer and IRQ status bits.
- `mtl_ipc_send_msg()` writes mailbox data and MTL IPC request/extension registers, deferring if TX is busy.
- `mtl_enable_interrupts()`, `mtl_enable_ipc_interrupts()`, and `mtl_disable_ipc_interrupts()` control host IPC/SoundWire interrupt masks.
- `mtl_dsp_pre_fw_run()`, `mtl_dsp_cl_init()`, and `mtl_power_down_dsp()` sequence DSP subsystem/core power and ROM boot handshake.
- `mtl_chip_info` and `arl_s_chip_info` describe ACE1.0 variants.

## Control Flow
Ops setup copies HDA common ops, installs MTL IPC IRQ handling and send-message hooks, sets debug maps/dumps, pre/post firmware callbacks, core get/put, IPC4 private state, external library loading, and DAI ops. Pre-firmware run powers the DSP subsystem, powers the gated DSP domain, and keeps SoundWire IO power ungated when ACPI reports active links. Code-loader init sends a ROM purge/load request, powers the primary core, waits for ROM IPC done, enables interrupts, and optionally waits for ROM init or firmware-entered state. IRQ thread handles DSP replies, notifications, host-done/dsp-done acknowledgements, and delayed IPC sends.

## Dependencies
The file depends on HDA common code, IPC4 private structures, ACE register definitions in `mtl.h`, HDA IPC helpers, telemetry dump helpers, debugfs, firmware headers, and SOF IPC/PM callback tables.

## Integration Points
`pci-mtl.c` uses `sof_mtl_set_ops()` and the MTL/ARL descriptors. `lnl.c` builds on these ops and overrides selected lifecycle behavior. Generic HDA interrupt dispatch calls MTL descriptor callbacks for IPC and SoundWire IRQ checks. IPC4 core code uses the mailbox/window offset callbacks and reply/notification path.

## Risks
The file contains hardware-critical polling and power sequencing where timing delays and masks are platform-specific. Delayed IPC TX depends on correct busy/done interrupt ordering. The source includes apparent syntax/maintenance issues such as an extra closing brace after `mtl_enable_sdw_irq()` and a duplicated `int ret;` declaration in `mtl_power_down_dsp()`, which would be build-breaking in this exact form. Power register selection changes for ACE versions above 2.0, so descriptor `hw_ip_version` must remain accurate.

## Test and Build Signals
Build coverage should catch syntax issues, IPC4 private allocation, telemetry references, and exported namespace use. Runtime validation includes firmware boot over cold and IMR paths, IPC request/reply/notification exchange, SoundWire interrupt enable polling, debug dumps on boot failure, D0i3 scheduling after IPC, and primary-core power refcount transitions.
