# Research: sources/linux/drivers/crypto/hisilicon/qm.c

## Purpose
`qm.c` is the shared queue-manager implementation for HiSilicon accelerator devices. It owns queue-pair lifecycle, submission/completion mechanics, mailbox and doorbell programming, EQ/AEQ interrupt handling, SR-IOV queue assignment, reset/error recovery, runtime PM, and the UACCE-facing queue plumbing used by accelerator-specific drivers.

## Important APIs/Data Structures
- `struct qm_mailbox`, `struct qm_doorbell`: packed command formats used to talk to hardware control paths.
- `struct hisi_qm_hw_ops`: versioned hardware operations table for VFT access, doorbells, error handling, MSI control, and PF/VF inter-function communication.
- `struct qm_sqc`, `struct qm_cqc`, `struct qm_eqc`, `struct qm_aeqc` from `qm_common.h`: queue context records moved through the mailbox path.
- `hisi_qm_init()`, `hisi_qm_start()`, `hisi_qm_stop()`, `hisi_qm_uninit()`: top-level device lifecycle entry points exported to accelerator drivers.
- `hisi_qp_send()`, `hisi_qm_alloc_qps_node()`, `hisi_qm_free_qps()`: queue-pair allocation and request submission APIs.
- `hisi_qm_mb()`, `hisi_qm_mb_read()`, `qm_set_and_get_xqc()`: serialized mailbox helpers for queue context programming and inspection.
- `hisi_qm_sriov_enable()`, `hisi_qm_sriov_disable()`, `hisi_qm_sriov_configure()`: PF-side VF provisioning.

## Control Flow
- Initialization starts in `hisi_qm_init()`: enable PCI resources, map BARs, detect hardware version/capabilities, register IRQs, allocate DMA memory for EQ/AEQ/SQC/CQC plus per-QP buffers, initialize workqueues, then enable command/migration support.
- Runtime activation happens in `hisi_qm_start()`: PFs optionally program VFT queue ownership, EQ/AEQ contexts are cleared and pushed through mailbox commands, SQC/CQC base tables are registered, prefetch is initialized, and EQ/AEQ interrupts are unmasked.
- Submission uses `hisi_qp_send()`: reserve an SQ entry, copy the SQE, ring the SQ doorbell, and rely on EQ/CQ processing to retire completions and decrement `qp_status.used`.
- Completion handling splits between `qm_eq_irq()` gathering finished queue IDs into per-QP work items and `qm_work_process()`/`qm_poll_req_cb()` invoking either `event_cb` or `req_cb`, updating CQ head state, and acknowledging CQ progress through doorbells.
- AEQ handling in `qm_aeq_thread()` reacts to overflow and CQE error events by resetting the function or disabling affected QPs.
- Stop/reset flow uses `hisi_qm_stop()`, `qm_controller_reset_prepare()`, `qm_soft_reset()`, and `qm_controller_reset_done()` to quiesce QPs/VFs, disable MSI/MSE, optionally isolate SVA state, reset the controller, rebuild hardware state, and restart kernel-owned queues.

## Dependencies
- Linux PCI, IRQ, ACPI, DMA, IDR, PM runtime, workqueue, UACCE, SR-IOV, and synchronization primitives.
- `linux/hisi_acc_qm.h` for public QM and QP structures shared with accelerator drivers.
- `qm_common.h` for queue context layouts and helper prototypes.
- ARM64-specific inline assembly in `qm_mb_read()` and `qm_mb_write()` for atomic 128-bit mailbox transfers.

## Integration Points
- Accelerator-specific drivers call the exported init/start/stop/QP APIs and provide `register_to_crypto` / `unregister_from_crypto` hooks through `struct hisi_qm_list`.
- UACCE integration is wired through `uacce_qm_ops`, enabling user-space queue acquisition, mmap, start/stop, isolation thresholds, and ioctl-driven SQ type changes.
- PF/VF coordination is implemented through versioned IFC helpers, mailbox-capable ping commands, and VFT programming.
- Error handling integrates with device-specific `err_ini` callbacks for device-private reset preparation, AXI error gating, and post-reset hardware reinitialization.

## Risks
- Mailbox correctness depends on the ARM64 128-bit load/store path; non-ARM64 builds compile the helpers but effectively lack the transfer implementation.
- Queue stop/reset code intentionally runs with limited locking around in-flight submissions; the comments note races with reset and expect callbacks or post-reset cleanup to absorb lost work.
- Version-specific branches are dense: V1/V2/V3/V4 choose different doorbells, VFT encodings, MSI handling, and inter-function messaging, so feature mismatches can fail subtly.
- SR-IOV reset paths mix PF-driven VF notifications with direct VF iteration, making partial-VF failure handling a likely maintenance hotspot.
- Error recovery modifies queue contexts and invalidates user queues during non-normal stops; consumers that do not tolerate aborted SQEs can observe unexpected callback/error behavior.

## Test/Build Signals
- Multiple `EXPORT_SYMBOL_GPL` declarations show this file is intended as reusable kernel infrastructure rather than a standalone driver.
- The file contains explicit PM suspend/resume paths, SR-IOV configuration entry points, and AER-oriented error handling, signaling it is expected to build in kernels with PCIe recovery and runtime PM enabled.
- Capability probing and hardware-version dispatch tables indicate the same source is built across multiple hardware generations.
- The presence of UACCE ops and `CONFIG_ARM64` mailbox assembly are compile-time signals that build coverage should include both accelerator-user-space and architecture-specific configurations.
