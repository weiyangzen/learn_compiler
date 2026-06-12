# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_sriov.h

## Purpose

`qed_sriov.h` defines the PF-side SR-IOV state model, public operations, conditional stubs, and helper macros used by the `qed` driver. It bridges PCI SR-IOV capability discovery, per-VF resource/mailbox state, bulletin-board state, workqueue flags, and hypervisor-facing operations.

## Important APIs and Data Structures

- Configuration macros include `IS_VF()`, `IS_PF()`, `IS_PF_SRIOV()`, `IS_PF_SRIOV_ALLOC()`, `QED_MAX_VF_CHAINS_PER_PF`, and fixed VF filter limits.
- `struct qed_public_vf_info` stores externally visible VF policy/configuration: forced MAC/VLAN, current VF MAC, link state, TX rate, trust state, requested promiscuous modes, and accept-any-VLAN state.
- `struct qed_iov_vf_init_params` passes per-VF queue allocation choices into hardware initialization.
- `struct qed_hw_sriov_info` captures PCI SR-IOV capability data for the whole device: capability position, counts, offset/stride, VF device ID, page size, function link, and first VF index for the PF.
- `struct qed_iov_vf_mbx` owns PF-side DMA buffers and state for one VF-PF mailbox transaction.
- `struct qed_vf_queue`, `struct qed_vf_queue_cid`, and `struct qed_vf_info` represent per-VF queues, CIDs, status blocks, bulletin, acquisition data, identifiers, active queue counts, spoof/trust state, shadow filters, and configured bulletin features.
- `struct qed_pf_iov` is the per-hwfn PF SR-IOV container with the VF array, pending FLR bitmap, and DMA-coherent mailbox/reply/bulletin allocations.
- `enum qed_iov_wq_flag` enumerates delayed-work tasks for VF messages, PF filter updates, bulletin posts, FLR cleanup, trust changes, and stop requests.
- When `CONFIG_QED_SRIOV` is disabled, most APIs compile to no-op or negative/false inline stubs.

## Control Flow

The header declares a lifecycle where `qed_iov_hw_info()` discovers PCI capability, `qed_iov_alloc()` allocates PF IOV state and mailboxes, `qed_iov_setup()` maps per-VF structures onto the allocations, and `qed_iov_free()`/`qed_iov_free_hw_info()` clean them up. Event flow enters through `qed_sriov_eqe_event()` or `qed_sriov_vfpf_malicious()`, schedules work with `qed_schedule_iov()`, and uses per-VF mailbox/bulletin state. Iteration over active VFs is abstracted by `qed_for_each_vf`, which repeatedly calls `qed_iov_get_next_active_vf()`.

## Dependencies

The header includes Linux types and local `qed_vf.h`, and it relies on HSI/channel TLV definitions, bulletin definitions, maximum VF constants, queue constants, and `struct qed_hwfn`/`struct qed_dev` from surrounding driver headers. External users depend on `qed_iov_ops_pass`, a `struct qed_iov_hv_ops` implementation exported by `qed_sriov.c`.

## Integration Points

`qed_sriov.c` implements the declared SR-IOV APIs. `qed_sp_commands.c` includes this header for PF/VF checks and VF tunnel update routing. `qed_spq.c` includes it to ignore Ethernet CQE completions for VF devices and to allow common async SR-IOV event registration. Upper layers use `qed_iov_ops_pass` for VF configuration such as enabling VFs, forced MAC/VLAN, VF config queries, link state, spoof check, rate limits, and trust.

## Risks

The header encodes many fixed limits: VF filters, queue chains, and bitmap array length. Code must keep these aligned with firmware and `MAX_NUM_VFS`; otherwise mailbox allocation or FLR bitmaps can under-cover VFs. The enabled/disabled SR-IOV inline stubs change behavior at compile time, so callers must tolerate silent no-op behavior when `CONFIG_QED_SRIOV` is absent. Per-VF state combines policy, hardware resources, and mailbox state, so lifecycle mistakes can leave stale bulletin/filter/queue data across VF reset or reacquire.

## Test and Build Signals

Build signals include successful compilation with both `CONFIG_QED_SRIOV=y` and without it, verifying that real declarations and inline stubs satisfy callers. Runtime signals are correct VF enumeration through `qed_for_each_vf`, successful mailbox setup, valid bulletin updates, FLR marking, and proper behavior of hypervisor operations exposed through `qed_iov_ops_pass`.
