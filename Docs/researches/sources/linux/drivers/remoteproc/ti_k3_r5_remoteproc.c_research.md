# Research: sources/linux/drivers/remoteproc/ti_k3_r5_remoteproc.c

## Purpose

This file implements the remoteproc platform driver for Texas Instruments K3 R5F clusters. It discovers R5F child cores from device tree, configures cluster mode, TCM layout, resets, TI-SCI processor control, mailboxes, reserved memory, and registers one or two `struct rproc` instances depending on split, lockstep, single-CPU, or single-core operation.

## Important APIs/Data Structures

- `enum cluster_mode` describes split, lockstep, single-CPU, and single-core modes.
- `struct k3_r5_soc_data` records SoC variations such as doubled TCM size, TCM ECC auto-init, single-CPU support, single-core support, and shared K3 remoteproc memory metadata.
- `struct k3_r5_cluster` owns the parent cluster device, selected mode, core list, wait queue for core ordering, and SoC data.
- `struct k3_r5_core` represents each child R5F core, including `struct k3_rproc`, SRAM ranges, TCM enable flags, LOCZRAMA state, and reset-release state.
- `k3_r5_rproc_ops` supplies remoteproc callbacks: `prepare`, `unprepare`, `start`, `stop`, `kick`, and `da_to_va`.
- TI-SCI helper calls from `ti_sci_proc.h` program boot configuration, control halt/run state, and query processor status.

## Control Flow

Probe begins in `k3_r5_probe()`, reads OF match data, parses `ti,cluster-mode`, validates the number of available child cores, populates child platform devices, initializes `k3_r5_core` objects, and then calls `k3_r5_cluster_rproc_init()`.

`k3_r5_cluster_rproc_init()` allocates a `struct rproc` for each usable core, obtains TI-SCI and reset handles, parses internal TCM memory, requests TI-SCI processor ownership, requests mailboxes, detects IPC-only versus remoteproc mode, configures processor mode, adjusts TCM sizes, initializes reserved memory, and adds the rproc. In lockstep, single-CPU, and single-core modes it stops after creating the primary rproc.

Remoteproc boot is split across callbacks. `prepare()` releases reset and optionally zeros TCMs before firmware loading. `start()` programs the boot vector and clears the halt bit. `stop()` sets the halt bit. `unprepare()` asserts reset and powers down. Split mode enforces core0-before-core1 power-up and core1-before-core0 power-down using `cluster->core_transition`; lockstep and single-CPU mode share cluster-wide reset release/assertion helpers.

`k3_r5_rproc_configure_mode()` detects bootloader-started cores and switches the rproc to detached IPC-only behavior by replacing start/stop/prepare callbacks with attach/detach/resource-table callbacks from the common K3 code.

## Dependencies

The driver depends on the Linux remoteproc core, platform and OF APIs, reset framework, TI-SCI protocol, OMAP/K3 mailbox helpers, reserved memory handling, runtime device resources, and shared K3 remoteproc helpers from `ti_k3_common.h`, `omap_remoteproc.h`, and `remoteproc_internal.h`.

## Integration Points

- Device tree compatibles include `ti,am654-r5fss`, `ti,j721e-r5fss`, `ti,j7200-r5fss`, `ti,am64-r5fss`, `ti,am62-r5fss`, and `ti,j721s2-r5fss`.
- Child core nodes provide firmware names, `ti,sci`, `ti,sci-dev-id`, `ti,sci-proc-ids`, optional TCM properties, optional SRAM phandles, memory resources, and reset handles.
- The remoteproc core calls the `rproc_ops` methods for lifecycle, address translation, and virtqueue kicks.
- TI-SCI mediates processor ownership, boot vector, halt/run control, reset-like module power control, and mode/status checks.

## Risks

- Split-mode sequencing is timing-sensitive; the two-second wait can fail if core0/core1 autoboot ordering is unexpected.
- IPC-only detection depends on TI-SCI power state, local reset status, and halt state matching exactly.
- Lockstep configuration contains firmware workarounds that temporarily program per-core settings before enabling lockstep; regressions here can leave asymmetric TCM or mode state.
- TCM device-address mapping still has a TODO for richer R5 region-register placement.
- Error paths in split mode must avoid leaving core0 attached or running when core1 initialization fails.

## Test/Build Signals

Successful build requires the remoteproc, TI-SCI, reset, mailbox, OF, and K3 common helper symbols. Runtime signals include `rproc_add` success, TI-SCI request/configuration success, reserved memory initialization success, correct sysfs remoteproc state transitions, and expected logs for remoteproc versus IPC-only mode. There is no local KUnit in this file; validation is mainly platform boot, firmware load, attach/detach, and split/lockstep mode exercise.
