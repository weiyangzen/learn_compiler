# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf.c

## Purpose
`wx_vf.c` implements the VF-side low-level hardware and mailbox operations shared by Wangxun VF drivers. It resets the VF, stops queues, sends configuration requests to the PF, negotiates mailbox API version, receives link state notifications, and derives link speed from PF or VF status registers.

## important APIs/data structures
Exported APIs include `wx_init_hw_vf()`, `wx_reset_hw_vf()`, `wx_stop_adapter_vf()`, `wx_set_rar_vf()`, `wx_update_mc_addr_list_vf()`, `wx_update_xcast_mode_vf()`, `wx_get_link_state_vf()`, `wx_set_vfta_vf()`, `wx_get_mac_addr_vf()`, `wx_get_fw_version_vf()`, `wx_set_uc_addr_vf()`, `wx_rlpml_set_vf()`, `wx_negotiate_api_version()`, `wx_get_queues_vf()`, and `wx_check_mac_link_vf()`. Key state is in `struct wx`, especially `mbx`, `vfinfo`, `mac`, `link`, `speed`, and `notify_down`.

## control flow
VF reset calls `wx_stop_adapter_vf()`, asserts `WX_VXCTRL_RST`, waits for PF reset indication, restores MSI-X backing registers if present, optionally enables AML BME, clears VF registers, then sends `WX_VF_RESET` and consumes the PF ACK/NACK. Most configuration functions format a mailbox request, call the internal write/read helper, and interpret ACK/NACK bits. Link checking reads pending PF mailbox messages first and falls back to direct `WX_VXSTATUS` physical link polling.

## Dependencies
This file depends on `wx_type.h`, `wx_hw.h`, `wx_mbx.h`, and `wx_vf.h`, plus Linux ethernet and PCI helpers. It relies heavily on PF support in `wx_sriov.c` for mailbox command acceptance.

## integration points
`wx_vf_common.c` uses these functions for VF reset, open, Rx mode, MTU, MAC, and watchdog link update flows. `ngbevf_main.c` initializes mailbox parameters and then invokes this VF stack during probe.

## Risks
Mailbox synchronization is central; callers must hold `mbx_lock` around multi-step operations where required. This snapshot has duplicated `netdev_for_each_mc_addr()` text inside `wx_update_mc_addr_list_vf()`, duplicated assignment in `wx_get_queues_vf()`, and a suspicious `msgbuf[0] |= BIT(vlan_offload)` where `vlan_offload` is always false. These are risk markers for compile or logic defects. VF reset depends on PF being up and responsive.

## test/build signals
Build signal comes from the `ngbevf` module and any other VF driver linking libwx VF symbols. Runtime signals include successful VF probe, PF-assigned MAC receipt, API 1.3 negotiation, `ip link set vf` changes reflected in the guest, link carrier transitions, VLAN requests, and multicast/promiscuous mode changes.
