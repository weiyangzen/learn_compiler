# Research: sources/linux/drivers/remoteproc/st_remoteproc.c

## Purpose
This file implements an STMicroelectronics remote processor platform driver for ST40/ST231-style cores. It controls boot address registers, clocks, resets, optional mailboxes, reserved-memory carveouts, and remoteproc registration.

## Important APIs/Data Structures
Local structures are `struct st_rproc_config` for SoC-specific reset and boot-address masks, and `struct st_rproc` for runtime reset, clock, boot syscon, and mailbox state. The `st_rproc_ops` table supplies `kick`, `start`, `stop`, `parse_fw`, ELF load/find/sanity/get-boot callbacks.

## Control Flow
Probe allocates a remoteproc, disables IOMMU use, reads match data, parses resets/clock/boot syscon, determines whether the processor is already enabled, optionally initializes mailbox clients/channels, and calls `rproc_add()`. Firmware parsing enumerates reserved memory regions: normal regions become mapped carveouts, while `vdev0buffer` becomes a reserved-memory-backed vdev buffer entry. It then loads the ELF resource table. Start writes the masked boot address through regmap, enables the clock, deasserts configured resets, and logs the boot address. Stop asserts configured resets and disables the clock. Mailbox callbacks map vq0/vq1 messages to `rproc_vq_interrupt()`, while `kick` sends the vqid on the corresponding TX mailbox.

## Dependencies
The file depends on clocks, reset controllers, regmap/syscon, mailbox framework, OF reserved memory, platform devices, DMA mapping headers, and remoteproc/ELF helper functions.

## Integration Points
The driver registers as `st-rproc` with OF compatibles `st,st40-rproc` and `st,st231-rproc`. It feeds carveouts into remoteproc core before resource handling and relies on `remoteproc_virtio.c` for vdev/rpmsg operation. Mailbox names `vq0_rx`, `vq0_tx`, `vq1_rx`, and `vq1_tx` integrate with platform IPC.

## Risks
The start error path's reset rollback must match configured reset availability; a power-reset failure path asserts `sw_reset`, which matters when configs change. Existing-running cores are marked `RPROC_RUNNING` with power increment rather than a detached attach model, so shutdown semantics need platform validation. Reserved-memory naming controls whether memory is mapped or treated as vdev buffers. Mailbox operation is optional, so remoteproc control can succeed without rpmsg.

## Test/Build Signals
Build signals include `module_platform_driver(st_rproc_driver)` and OF match table registration. Runtime signals include successful clock prepare, reset acquisition, mailbox channel acquisition when `mbox-names` exists, `remoteprocX` availability, "Started from ..." on boot, and no-message debug logs for empty virtqueues.
