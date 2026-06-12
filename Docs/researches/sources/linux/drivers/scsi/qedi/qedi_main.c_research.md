# Research: sources/linux/drivers/scsi/qedi/qedi_main.c

## Purpose

`qedi_main.c` is the PCI, firmware, interrupt, queue, boot-configuration, recovery, and module lifecycle implementation for the qedi iSCSI offload driver. It acquires QED iSCSI operations, registers the iscsi transport, probes FastLinQ PCI devices, allocates hardware queues and userspace LL2/UIO plumbing, starts firmware offload services, handles CQEs and asynchronous firmware events, exposes iSCSI boot data, and tears everything down during remove, shutdown, or recovery.

## Important APIs and Data Structures

- Module parameters: `qedi_qed_debug`, `qedi_fw_debug`, `qedi_dbg_log`, `qedi_io_tracing`, `qedi_ll2_buf_size`, and `qedi_flags_override` control debugging, firmware debug level, tracing, LL2 buffer size, and firmware error flag behavior.
- `qedi_ops` is the global `struct qed_iscsi_ops` provider acquired from the QED core. Most hardware operations flow through this pointer.
- `qedi_pci_driver` binds PCI probe/remove/shutdown/suspend and PCI error handlers to supported QLogic device IDs.
- `qedi_cb_ops` registers callbacks for link updates, recovery, hardware errors, and TLV data.
- Per-CPU `struct qedi_percpu_s` instances hold completion work lists and I/O threads used by fastpath interrupt completion processing.
- UIO structures (`qedi_uio_dev`, `qedi_uio_ctrl`, LL2 rings/buffers) provide packet exchange with userspace iSCSI offload tooling.
- Global queue resources include BDQ buffers/PBLs, CQ rings/PBLs, firmware PF parameters, NVM iSCSI config buffers, and task/ITT maps.
- Boot sysfs callbacks export NVM iSCSI initiator, target, and Ethernet data through the generic iSCSI boot sysfs framework.

## Control Flow

Module load starts in `qedi_init()`. It obtains QED iSCSI ops, initializes debugfs when configured, registers `qedi_iscsi_transport`, initializes per-CPU work lists, registers CPU hotplug callbacks, and registers the PCI driver. Module exit unregisters PCI, CPU hotplug, and iscsi transport state and returns QED ops.

PCI probe flows through `qedi_probe()` to `__qedi_probe(..., QEDI_MODE_NORMAL)`. It allocates an iscsi host/private `qedi_ctx`, probes the QED common device, fills hardware info, allocates iSCSI PF parameters and global queues, prepares fastpath status blocks, starts QED slowpath, configures interrupts, starts LL2, starts the QED iSCSI function, initializes debugfs, adds the iscsi host, allocates UIO rings, creates CID and connection-manager memory, allocates ITT maps, creates TMF/offload workqueues, initializes recovery work, reserves task ID 0, exposes boot information, and notifies management firmware of driver state.

Firmware events enter `qedi_iscsi_event_cb()`. It decodes `iscsi_eqe_data`, finds the endpoint by ICID, moves endpoint state for connect completion or terminate completion, wakes the relevant wait queue, and delegates iSCSI/TCP error events to `qedi_process_iscsi_error()` or `qedi_process_tcp_error()` in `qedi_iscsi.c`.

Interrupt handling starts with MSI-X setup in `qedi_setup_int()`/`qedi_request_msix_irq()`. `qedi_msix_handler()` disables the status block, drains completions through `qedi_process_completions()`, updates the status block index, and re-enables interrupts once no more work is pending. `qedi_process_completions()` compares CQ consumer and firmware producer indexes, converts CQEs into per-CPU work items via `qedi_queue_cqe()`, and wakes the CPU I/O thread.

LL2/UIO flow starts with `qedi_ll2_rx()`, which filters ARP/IP/IPv6 frames, handles VLAN tags, queues received packets onto `ll2_skb_list`, and wakes `qedi_ll2_recv_thread()`. The thread copies packet data and BD metadata into the UIO-mapped rings and notifies userspace. Transmit from userspace is handled from `qedi_data_avail()` in `qedi_iscsi.c`, using `qedi_ops->ll2->start_xmit()`.

Recovery starts from PCI error detection, link/hardware callbacks, or connection failure scheduling. `qedi_recovery_handler()` marks all sessions failed, calls QED recovery prolog, removes hardware state in recovery mode, reprobes in recovery mode, and clears `QEDI_IN_RECOVERY`. Normal remove/shutdown call `__qedi_remove()`, which removes the iscsi host, destroys workqueues, stops debugfs, frees IRQs, stops QED/LL2, cancels delayed work, frees PF/global queue resources, updates management firmware state, removes QED common state, destroys fastpath and UIO/CID/ITT resources, stops LL2 thread, destroys boot ksets, and frees the iscsi host.

## Dependencies

- Linux PCI, module, CPU hotplug, interrupt, DMA, kthread, workqueue, net/ARP/VLAN, UIO, and iSCSI boot sysfs APIs.
- Linux SCSI and libiscsi host APIs through `qedi_host_template` and `qedi_iscsi_transport`.
- QED common and iSCSI firmware operations for probing, slowpath, interrupts, LL2, iSCSI function start/stop, NVM image fetch, management firmware state, link, doorbells, and recovery.
- Internal qedi files provide transport operations, debugfs operations, send/receive completion handling, and constants via `qedi.h`, `qedi_gbl.h`, and `qedi_iscsi.h`.
- `qedi_nvm_iscsi_cfg.h` supplies the NVM structure layout used by boot sysfs decoding.

## Integration Points

- `qedi_iscsi.c` depends on resources created here: transport registration, qedi context, LL2 state, CID table, ITT map, send queues, workqueues, and firmware callbacks.
- QED core integrates through `qed_get_iscsi_ops()`, `common->probe/remove/slowpath_*`, LL2 ops, interrupt ops, and iSCSI offload ops.
- The SCSI midlayer sees the host once `iscsi_host_add()` succeeds and calls into the qedi host/transport templates.
- Userspace iSCSI offload tooling communicates via UIO rings, LL2 packet callbacks, and path resolution messages.
- Management firmware receives driver state and TLV data through callback structures and update calls.

## Risks

- Probe has many staged allocations and hardware state transitions; every failure label must free only initialized resources and preserve correct ordering with QED slowpath/function state.
- Interrupt completion queuing stores solicited CQE work inside `qedi_cmd` objects and allocates unsolicted work dynamically; stale task IDs or premature command cleanup can corrupt completion routing.
- Recovery removes and reprobes hardware while sessions are being failed. Race control relies on driver flags, delayed work cancellation, and libiscsi failure handling.
- LL2/UIO ring sharing with userspace is sensitive to producer/consumer accounting, VLAN adjustment, and buffer size limits.
- Boot sysfs callbacks expose CHAP names/secrets from NVM structures; formatting must not read past fixed-size NVM fields or expose disabled targets incorrectly.
- The visible source contains malformed-looking text around `qedi_io_error_detected()` and some clipped/duplicated regions in the sampled subset, which are build-risk signals.

## Test and Build Signals

- Build signals include successful compilation of the qedi module with QED iSCSI support, UIO, SCSI transport, iSCSI boot sysfs, PCI, and debugfs variants.
- Probe smoke tests should validate PCI bind/unbind, transport registration, IRQ allocation/free, LL2 start/stop, queue allocation/free, and management firmware state updates.
- Runtime tests should cover login/offload, SCSI I/O completion, unsolicted CQEs, LL2 packet exchange, CPU hotplug online/offline behavior, boot sysfs reads, and module unload.
- Error tests should cover allocation failures in probe, QED probe/start failures, MSI-X request failures, NVM image absence, PCI error recovery, shutdown during active sessions, and link/firmware error events.
