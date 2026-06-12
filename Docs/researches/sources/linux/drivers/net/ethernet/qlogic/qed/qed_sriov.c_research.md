# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_sriov.c

## Purpose

`qed_sriov.c` implements PF-side SR-IOV support for the `qed` Ethernet driver. It discovers and allocates VF resources, initializes VF hardware access, processes VF-PF mailbox TLVs, maintains bulletin boards, handles VF FLR and malicious indications, exposes hypervisor operations, and runs a delayed workqueue for asynchronous SR-IOV tasks.

## Important APIs and Data Structures

- VF lifecycle ramrods: `qed_sp_vf_start()` and `qed_sp_vf_stop()` build common VF start/stop ramrods on the SPQ.
- Validation helpers cover VF IDs, queue ownership/state, status blocks, active queues, TLV lengths, and PF sanity checks.
- Allocation/setup APIs are `qed_iov_hw_info()`, `qed_iov_alloc()`, `qed_iov_setup()`, `qed_iov_free()`, and `qed_iov_free_hw_info()`.
- Hardware resource routines include `qed_iov_init_hw_for_vf()`, `qed_iov_release_hw_for_vf()`, IGU status-block allocation/free, VF interrupt enable/disable, permission-table programming, and VF access enablement.
- Mailbox helpers include `qed_add_tlv()`, `qed_dp_tlv_list()`, `qed_iov_search_list_tlvs()`, `qed_iov_copy_vf_msg()`, `qed_iov_send_response()`, and many `qed_iov_vf_mbx_*()` handlers for acquire, vport start/stop/update, queue start/stop/update, unicast filter, close, release, interrupt cleanup, tunnel update, coalescing, and bulletin MAC update.
- Bulletin helpers manage forced MAC/VLAN, trusted VF MACs, UDP tunnel ports, link state, CRC/version updates, and DMA propagation to VF memory.
- FLR handlers include `qed_iov_mark_vf_flr()`, `qed_iov_vf_flr_cleanup()`, `qed_iov_execute_vf_flr_cleanup()`, and DORQ/PBF polling helpers.
- Public operations are collected in `qed_iov_ops_pass`: configure SR-IOV, set MAC/VLAN/link/spoof/rate/trust, and get VF config.

## Control Flow

PCI discovery starts in `qed_iov_hw_info()`, which skips kdump/VF contexts, finds the SR-IOV extended capability, reads PCI SR-IOV fields, validates VF counts, and computes the first VF index. `qed_iov_alloc()` allocates `struct qed_pf_iov`, registers the common async event callback, and allocates DMA-coherent request, reply, and bulletin arrays. `qed_iov_setup()` initializes each `struct qed_vf_info` with mailbox pointers, IDs, vport IDs, queue/filter limits, and bulletin memory.

SR-IOV enablement enters through `qed_sriov_configure()` and `qed_sriov_enable()`. For each hwfn and requested VF, queue IDs are assigned, IGU status blocks are allocated, link data is copied into the bulletin, VF internal access is enabled, and finally `pci_enable_sriov()` exposes the VFs. Disablement flushes workqueues, marks VFs as disabling, optionally calls `pci_disable_sriov()`, waits for stopped VFs, releases hardware state, and clears WFQ state.

Mailbox flow starts when `qed_sriov_eqe_event()` receives `COMMON_EVENT_VF_PF_CHANNEL`; it records the VF request DMA address and schedules `QED_IOV_WQ_MSG_FLAG`. `qed_handle_vf_msg()` copies each pending VF message into PF DMA memory and dispatches `qed_iov_process_mbx_req()`, which switches on the first TLV type and calls the matching handler. Handlers validate VF state/resources, call firmware slow-path helpers as needed, update VF software state, build PFVF response TLVs, and DMA the response back to the VF.

The delayed work function `qed_iov_pf_task()` serializes FLR cleanup, pending VF messages, PF-forced unicast updates, bulletin posts, and trust changes according to atomic work flags.

## Dependencies

The file depends on Linux Ethernet helpers, CRC32, vmalloc, crash-dump detection, and `linux/qed/qed_iov_if.h`. Local dependencies include context allocation, HSI/TLV definitions, IRO offsets, hardware/register access, init operations, interrupts, MCP link/MFW calls, slow-path posting, VF helpers, DMAE, queue/vport/filter slow-path helpers, coalescing helpers, rate limiting/WFQ, PCI SR-IOV APIs, workqueues, and PTT acquisition. It also depends heavily on constants and structures from `qed_sriov.h` and `qed_vf.h`.

## Integration Points

This file integrates with SPQ through VF start/stop ramrods and other Ethernet slow-path calls. It integrates with the event queue by registering `qed_sriov_eqe_event()` for common protocol async events. It integrates with PF management through `qed_iov_ops_pass`, which upper layers can use for `ndo`-style VF configuration. It integrates with MCP for VF MSI-X setup, link state/capability data, eswitch mode, MFW version, and FLR acknowledgement. It integrates with VF drivers through the VF-PF TLV mailbox ABI and bulletin boards.

## Risks

Mailbox parsing is exposed to VF input and relies on TLV length checks, known-type checks, queue/status-block validation, and malicious-VF state to avoid misuse. The function `qed_iov_get_next_active_vf()` loops with `i` but validates `rel_vf_id`, which is a notable maintenance risk for active-VF iteration semantics. Forced MAC/VLAN, trust changes, and shadow filter restoration interact in complex ways; stale shadow state can reapply filters after forced settings are removed. FLR cleanup depends on DORQ/PBF polling and final cleanup ordering before VF access is re-enabled. Several flows schedule work again when PTT acquisition fails, so persistent PTT pressure can delay mailbox, bulletin, or FLR handling.

## Test and Build Signals

Build signals include successful compilation with SR-IOV enabled, HSI TLV compatibility, and no missing references to VF, Ethernet slow-path, MCP, DMAE, and workqueue helpers. Runtime signals include successful `pci_enable_sriov()`/`pci_disable_sriov()`, VF acquire responses with expected resources, vport and queue start/stop success, bulletin version/CRC changes visible to VFs, correct forced MAC/VLAN/trust behavior, coalescing read/update responses, tunnel update propagation, FLR acknowledgements to MCP, and absence of malicious/unknown TLV or mailbox DMA failure logs during normal VF operation.
