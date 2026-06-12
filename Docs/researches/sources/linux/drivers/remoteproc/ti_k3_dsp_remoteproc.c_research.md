# Research: sources/linux/drivers/remoteproc/ti_k3_dsp_remoteproc.c

## Purpose
This file implements TI K3 DSP remoteproc support for C66, C71, and C7xv cores. It supplies DSP-specific boot-address programming and SoC-compatible data while reusing the common K3 remoteproc machinery.

## Important APIs/Data Structures
The main operation table is `k3_dsp_rproc_ops`, with DSP-specific `start` plus common stop, attach, detach, kick, address translation, and loaded-resource-table callbacks. Compatible data arrays describe internal memories for C66 (`l2sram`, `l1pram`, `l1dram`), C71 (`l2sram`, `l1dram`), and C7xv (`l2sram`) plus boot alignment and local-reset usage.

## Control Flow
Probe obtains match data and firmware name, allocates a managed remoteproc, disables IOMMU, disables recovery, conditionally installs prepare/unprepare callbacks for local-reset devices, initializes the K3 private object, requests mailbox, gets TI-SCI handle and device ID, obtains reset and TI-SCI processor control, requests the processor, maps internal memories, initializes reserved memory, queries initial power state, chooses IPC-only detached mode if already on, then registers the remoteproc. Start validates `rproc->bootaddr` against the compatible-specific alignment, programs TI-SCI processor config with the boot address, and calls the common K3 start path. Remove detaches if still attached.

## Dependencies
The file depends on TI-SCI processor APIs, reset control, mailbox support through common K3 code, OF match data/properties, reserved memory, and remoteproc core allocation/registration.

## Integration Points
It matches `ti,j721e-c66-dsp`, `ti,j721e-c71-dsp`, `ti,j721s2-c71-dsp`, and `ti,am62a-c7xv-dsp`. It integrates with `ti_k3_common.c` for most lifecycle work and with remoteproc core for ELF default loading, resource handling, virtio, and sysfs/debugfs.

## Risks
Recovery is disabled, so crash mailbox messages logged by common code do not automatically restore the DSP. Boot alignment is device-data-driven; incorrect data can reject valid firmware or allow invalid boot vectors. IPC-only mode assumes firmware and resource-table placement follow common K3 contracts. Remove only handles the attached state explicitly because managed remoteproc cleanup handles normal removal.

## Test/Build Signals
Runtime signals include firmware-name parsing, TI-SCI resource acquisition, memory mapping logs, "configured DSP for IPC-only mode" or "remoteproc mode", boot address debug logs, and remoteproc registration. Build signals include OF module table generation and `module_platform_driver(k3_dsp_rproc_driver)`.
