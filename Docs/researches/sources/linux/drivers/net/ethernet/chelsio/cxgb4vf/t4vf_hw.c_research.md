# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_hw.c

## Purpose

`t4vf_hw.c` implements the VF driver's firmware and hardware-control layer. It provides mailbox command serialization, adapter readiness checks, parameter queries, link/port initialization, RSS configuration, VF resource discovery, VI/MAC/filter operations, port statistics, queue free commands, firmware reply handling, and adapter preparation. It is the control-plane counterpart to the SGE data path.

## Important APIs and Data Structures

- `t4vf_wait_dev_ready()` polls the VF PL who-am-I register until the device is accessible.
- `t4vf_wr_mbox_core()`, `t4vf_wr_mbox()`, and `t4vf_wr_mbox_ns()` send firmware commands through VF mailbox registers with serialized access, timeout handling, optional sleep/spin behavior, and command logging.
- `t4vf_port_init()` reads VI and port information, negotiates 32-bit port capability support, sets the hardware MAC, and initializes `struct link_config`.
- Parameter helpers include `t4vf_get_sge_params()`, `t4vf_get_vpd_params()`, `t4vf_get_dev_params()`, `t4vf_get_rss_glb_config()`, `t4vf_get_vfres()`, `t4vf_fl_pkt_align()`, `t4vf_bar2_sge_qregs()`, and `t4vf_get_pf_from_vf()`.
- RSS helpers include `t4vf_read_rss_vi_config()`, `t4vf_write_rss_vi_config()`, and `t4vf_config_rss_range()`.
- VI and filtering helpers include `t4vf_alloc_vi()`, `t4vf_free_vi()`, `t4vf_enable_vi()`, `t4vf_enable_pi()`, `t4vf_identify_port()`, `t4vf_set_rxmode()`, `t4vf_alloc_mac_filt()`, `t4vf_free_mac_filt()`, `t4vf_change_mac()`, and `t4vf_set_addr_hash()`.
- Event/stat helpers include `t4vf_get_port_stats()`, `t4vf_handle_fw_rpl()`, `t4vf_update_port_info()`, `t4vf_get_vf_mac_acl()`, and `t4vf_get_vf_vlan_acl()`.

## Control Flow

Mailbox flow is central. A caller builds a firmware command, calls a mailbox wrapper, and `t4vf_wr_mbox_core()` queues the request on `adapter->mlist`, waits until it owns mailbox access, verifies firmware/driver mailbox ownership, writes command words to VF mailbox data registers, flushes writes with readbacks, hands ownership to firmware, polls for a valid reply, copies the reply if requested, logs command/reply records, releases mailbox ownership, and removes the queue entry.

Adapter/port setup flows from readiness and parameter discovery into VI setup. `t4vf_prep_adapter()` identifies the adapter and initializes common state. `t4vf_get_*` helpers populate `adapter->params`, including SGE layout and resource limits. `t4vf_port_init()` reads VI metadata, optionally reads port metadata if the VF has capability, converts 16-bit or 32-bit firmware port capabilities, and initializes software link state.

RSS and filter operations are thin firmware-command translators. They validate supported RSS mode, pack command fields from host-native structures, and parse replies back into driver structures. Firmware asynchronous replies are routed by `t4vf_handle_fw_rpl()`, with port info updates decoded by `t4vf_handle_get_port_info()` and exposed through `t4vf_update_port_info()`.

## Dependencies

The file depends on Linux PCI, ethtool, timing, spinlock/list, and device logging APIs. It includes `t4vf_common.h` and `t4vf_defs.h` plus PF-shared Chelsio register, value, and firmware API headers. It depends on endian conversion macros and firmware command structures from `t4fw_api.h`. Several functions expect adapter state from `adapter.h`, including mailbox lock/list/log, chip parameters, PF/VF identifiers, and per-port `port_info`.

## Integration Points

- Called by probe/open/setup paths to discover resources before queues are created.
- Used by `sge.c` to allocate/free queues and obtain SGE alignment/BAR2 doorbell information.
- Used by netdev configuration paths for RX mode, MAC filters, hash filters, VLAN/MAC ACL discovery, and VI enable/disable.
- Feeds ethtool/statistics and link reporting through `struct link_config` and `struct t4vf_port_stats`.
- Receives firmware event replies and updates netdev carrier/link state via port info structures.

## Risks

- Mailbox ownership and timeout logic is concurrency-sensitive; list removal and mailbox owner transitions must remain balanced on every error path.
- Command sizes must be 16-byte aligned and fit the VF mailbox data area; command structure drift can break firmware communication.
- The T6 mailbox data base differs from T4/T5; wrong chip detection can make all mailbox commands fail.
- Firmware capability version handling is critical because 16-bit and 32-bit port capability formats are decoded differently.
- SGE BAR2 queue register calculations depend on PF/VF queue-per-page values and host page size fields retrieved from firmware.
- Several helpers translate packed firmware bitfields; endian or mask mistakes can misconfigure RSS, filters, or link state.

## Test and Build Signals

Build signals include successful compilation with current `t4fw_api.h` definitions and no missing prototypes against `t4vf_common.h`. Runtime signals include successful VF firmware reset, parameter discovery, VI allocation, port initialization, queue allocation/free, RSS programming, MAC filter operations, and port statistics reads. Negative-path tests should exercise mailbox timeouts/busy returns, unsupported RSS modes, old firmware without 32-bit port capabilities, and insufficient VF resource limits.
