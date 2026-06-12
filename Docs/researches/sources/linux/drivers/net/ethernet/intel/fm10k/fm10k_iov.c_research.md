# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_iov.c

## Purpose
`fm10k_iov.c` implements PF-side SR-IOV management for fm10k: VF mailbox message handling, VF reset events, mailbox fairness, suspend/resume of VF resources, SR-IOV enable/disable/configure, VF stat updates, and netdev VF control operations for MAC, VLAN, bandwidth, config, and stats.

## Important APIs and Data Structures
- VF mailbox handlers include `fm10k_iov_msg_error()` and `fm10k_iov_msg_queue_mac_vlan()`, wired through `iov_mbx_data`.
- Service paths include `fm10k_iov_event()` for VFLR reset events and `fm10k_iov_mbx()` for processing VF mailboxes.
- Lifecycle APIs include `fm10k_iov_suspend()`, `fm10k_iov_resume()`, `fm10k_iov_disable()`, and `fm10k_iov_configure()`.
- VF netdev ops include `fm10k_ndo_set_vf_mac()`, `fm10k_ndo_set_vf_vlan()`, `fm10k_ndo_set_vf_bw()`, `fm10k_ndo_get_vf_config()`, and `fm10k_ndo_get_vf_stats()`.
- Uses `struct fm10k_iov_data`, `struct fm10k_vf_info`, `struct fm10k_hw`, mailbox ops, IOV ops, and RCU for `interface->iov_data`.

## Control Flow
VF MAC/VLAN mailbox requests are validated against VF enable state, PF-assigned VLAN restrictions, locked MAC addresses, and multicast permissions. Valid VLAN changes call `hw->mac.ops.update_vlan()`, while MAC changes are queued through the PF MAC/VLAN request queue.

`fm10k_iov_event()` checks for VFLR events, reads the reset bitmap, resets affected VF resources, and reconnects their mailboxes under RCU protection. `fm10k_iov_mbx()` locks the PF mailbox, iterates VFs fairly from `next_vf_mbx`, drains the switch-manager mailbox, validates GLORTs, resets timed-out VFs, stops early if the SM mailbox lacks space, processes VF mailboxes, and records the next VF to avoid starvation.

Configuration disables existing VFs when possible, frees old data, allocates `fm10k_iov_data`, initializes PF/VF mailboxes, resumes hardware resources, and enables PCI SR-IOV. Resume assigns resources, configures VF RSS DGLORT mapping, sets each VF LPORT/default MAC/VLAN, masks AER completion abort reporting, and connects VF mailboxes. VF admin netdev ops update stored VF policy and call `fm10k_reset_vf_info()` to reset LPORT rules and reassign defaults.

## Dependencies
- Includes `fm10k.h`, `fm10k_vf.h`, and `fm10k_pf.h`.
- Uses PCI SR-IOV APIs, PCI AER config space access, RCU, mailbox/TLV helpers, fm10k PF/VF operation callbacks, MAC/VLAN queues, GLORT helpers, VLAN constants, and netdev VF structures.

## Integration Points
- PCI SR-IOV sysfs and netdev VF ndo hooks call configure and VF policy APIs.
- The fm10k service task calls IOV event/mailbox processing.
- PF switch-manager mailbox and MAC/VLAN queue process VF requests indirectly.
- Stats update path calls `fm10k_iov_update_stats()` before `ndo_get_vf_stats()` reports accumulated queue stats.

## Risks
- VF mailbox processing must avoid starving VFs while also preventing PF switch-manager mailbox timeout; the `next_vf_mbx` fairness state is important.
- VF MAC/VLAN validation protects against VLAN escape and locked-MAC bypass; mistakes here have isolation consequences.
- RCU-managed `iov_data` requires correct reader protection and teardown ordering.
- SR-IOV cannot be safely modified while VFs are assigned; code preserves current VFs and reports errors in that case.
- Masking completion abort AER is platform-protection behavior; removing it can turn benign VF reads into severe platform errors.

## Test and Build Signals
- Build with fm10k PF/VF/SR-IOV support verifies mailbox and netdev VF symbol linkage.
- Runtime signals include successful `sriov_numvfs` enable/disable, VF probe, VF reset recovery, fair mailbox progress under many VFs, correct rejection of invalid VF MAC/VLAN/bandwidth settings, accurate `ip link show` VF config, and plausible VF stats accumulation.
