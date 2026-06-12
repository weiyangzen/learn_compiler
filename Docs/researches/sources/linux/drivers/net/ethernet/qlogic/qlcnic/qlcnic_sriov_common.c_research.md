# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_common.c

## Purpose
This file implements SR-IOV logic shared by qlcnic PF and VF paths, with most of the VF-side driver bring-up and the bidirectional PF/VF back-channel transport. It initializes the `qlcnic_sriov` object, builds VF hardware and NIC operation tables, fragments mailbox payloads into back-channel messages, handles back-channel interrupts, queues async no-wait commands, polls firmware device state for VFs, and manages guest VLAN lists.

## Important APIs and Data Structures
- `qlcnic_sriov_init()` allocates `struct qlcnic_sriov`, VF array, back-channel workqueues, async queue, and PF vport defaults when running as PF.
- `qlcnic_sriov_cleanup()`, `__qlcnic_sriov_cleanup()`, `qlcnic_sriov_cleanup_list()`, and `qlcnic_sriov_cleanup_async_list()` tear down workqueues, transactions, VF vports, async commands, and VLAN allocations.
- `qlcnic_sriov_vf_set_ops()` and `qlcnic_sriov_vf_register_map()` install VF-specific hardware and NIC templates.
- `qlcnic_sriov_vf_init()` waits for device-ready state, configures VF interrupts and back-channel events, initializes the channel, reads vport/ACL information, and sets up the netdev.
- Back-channel helpers include `qlcnic_sriov_prepare_bc_hdr()`, `qlcnic_sriov_issue_bc_post()`, `__qlcnic_sriov_send_bc_msg()`, `qlcnic_sriov_send_bc_cmd()`, `qlcnic_sriov_handle_bc_event()`, `qlcnic_sriov_handle_bc_cmd()`, and `qlcnic_sriov_handle_bc_resp()`.
- VLAN helpers include `qlcnic_sriov_cfg_vf_guest_vlan()`, `qlcnic_sriov_alloc_vlans()`, `qlcnic_sriov_free_vlans()`, `qlcnic_sriov_add_vlan_id()`, `qlcnic_sriov_del_vlan_id()`, and `qlcnic_sriov_check_any_vlan()`.

## Control Flow
VF initialization sets module-loaded status, configures polling delay and MSI-X assumptions, waits for `QLC_83XX_IDC_DEV_READY`, sets rings/interrupts, creates SR-IOV state for one VF, enables back-channel events, sends channel init, retrieves vport info and ACL, then schedules delayed IDC polling. Mailbox commands from a VF are converted to `qlcnic_bc_trans` objects, fragmented into headers/payload chunks, posted through the mailbox back-channel, then advanced through the transaction states until response completion or abort. Back-channel interrupt events decode the target function and then complete channel-free notifications, dispatch FLR events, or pull command/response fragments from mailbox registers. VF reset polling transitions through ready, need reset, init reset, quiescent, failed, and unknown states to detach, reinitialize, or shut down the VF interface.

## Dependencies
The file depends on `qlcnic_sriov.h`, `qlcnic.h`, and `qlcnic_83xx_hw.h`. It relies on 83xx register access, mailbox work queues, qlcnic command allocation/free helpers, PCI state save, netdev attach/detach/up/down, NAPI and interrupt setup, PHY-independent qlcnic netdev setup, Linux workqueues, completions, mutexes, spinlocks, and bit operations.

## Integration Points
PF-specific command handling is delegated through `qlcnic_sriov_pf_process_bc_cmd()` and FLR checks/handlers when PF support is enabled. The VF hardware ops table routes normal mailbox commands through `qlcnic_sriov_issue_cmd()`, replacing direct firmware mailbox issue with back-channel transport. Multicast and unicast programming integrates with `qlcnic_set_multi()` and MAC/VLAN list management so guest VLAN changes update firmware filters.

## Risks
The back-channel transport is concurrency-sensitive: send state, channel state, active/pending lists, completions, async work, and FLR/reset flags interact closely. Timeout paths set `need_fw_reset` and clear mailbox-ready state, which can cascade into VF reset logic. Fragment payload pointer arithmetic assumes mailbox argument buffers are large enough and aligned for the back-channel payload layout. VLAN list mutations rely on `vlan_list_lock`; missed locking would corrupt guest VLAN state or MAC filter programming. VF cleanup must cancel delayed work and workqueue items before freeing the SR-IOV object.

## Test and Build Signals
Build signals include successful compilation of the VF hardware and NIC ops tables against the qlcnic core structures. Runtime signals include successful channel init/term, completed back-channel responses, VF netdev registration, successful ACL retrieval in PVID or guest VLAN mode, correct reaction to `QLC_83XX_IDC_DEV_*` state changes, and clean shutdown/resume without leaked transactions or queued async commands.
