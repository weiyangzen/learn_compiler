# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.c

## Purpose

`qlcnic_hw.c` implements the low-level hardware operations used by the qlcnic driver, especially the 82xx generation path. It translates driver requests into command descriptors, direct or windowed CRB accesses, flash/board reads, memory agent transactions, link/offload configuration, MAC filtering, loopback control, LED/beacon control, and suspend/resume helpers. The file is the adapter-facing hardware service layer beneath the netdev lifecycle in `qlcnic_main.c` and the data path in `qlcnic_io.c`.

## Important APIs and Data Structures

- `struct qlcnic_ms_reg_ctrl` describes the register layout used by 2M PCI memory-agent reads and writes, including OCM window, control, address, read-data, and write-data registers.
- `crb_128M_2M_map` maps internal 128M CRB address blocks/subblocks into the 2M BAR0 window used by PCI access helpers.
- `qlcnic_send_cmd_descs()` writes one or more firmware command descriptors into TX ring 0 and advances the command producer.
- MAC/filter APIs include `qlcnic_82xx_sre_macaddr_change()`, `qlcnic_nic_add_mac()`, `qlcnic_nic_del_mac()`, `qlcnic_flush_mcast_mac()`, `qlcnic_set_multi()`, `qlcnic_82xx_free_mac_list()`, `qlcnic_prune_lb_filters()`, and `qlcnic_delete_lb_filters()`.
- Offload/control APIs include `qlcnic_82xx_nic_set_promisc()`, `qlcnic_82xx_config_intr_coalesce()`, `qlcnic_82xx_set_rx_coalesce()`, `qlcnic_82xx_config_hw_lro()`, `qlcnic_config_bridged_mode()`, `qlcnic_82xx_config_rss()`, `qlcnic_82xx_config_ipaddr()`, `qlcnic_82xx_linkevent_request()`, `qlcnic_change_mtu()`, `qlcnic_fix_features()`, and `qlcnic_set_features()`.
- Register/memory APIs include `qlcnic_ind_rd()`, `qlcnic_ind_wr()`, `qlcnic_82xx_hw_read_wx_2M()`, `qlcnic_82xx_hw_write_wx_2M()`, `qlcnic_get_ioaddr()`, `qlcnic_pci_mem_read_2M()`, `qlcnic_pci_mem_write_2M()`, `qlcnic_82xx_read_crb()`, and `qlcnic_82xx_write_crb()`.
- Board/device APIs include `qlcnic_82xx_get_board_info()`, `qlcnic_82xx_config_led()`, `qlcnic_82xx_get_beacon_state()`, `qlcnic_82xx_get_func_no()`, `qlcnic_82xx_api_lock()`, `qlcnic_82xx_api_unlock()`, `qlcnic_82xx_shutdown()`, and `qlcnic_82xx_resume()`.

## Control Flow

Firmware command flow is descriptor-ring based. `qlcnic_send_cmd_descs()` first checks `__QLCNIC_FW_ATTACHED`, locks TX ring 0, verifies space with `qlcnic_tx_avail()`, copies descriptors into the ring, updates `tx_ring->producer`, and notifies hardware with `qlcnic_update_cmd_producer()`. Most configuration routines in this file construct a `struct qlcnic_nic_req`, encode the port and opcode in `req_hdr`, fill request words, and submit through this path.

MAC programming starts in `qlcnic_set_multi()`, which either dispatches SR-IOV VF handling or calls `__qlcnic_set_multi()`. The 82xx path always installs the adapter unicast and broadcast addresses, optionally installs multicast and unicast filter-list entries, chooses the VPORT miss mode from netdev flags and hardware filter limits, and toggles driver/RX MAC learning state when promiscuous mode is needed. Per-address add/delete is mirrored into `adapter->mac_list` after successful firmware programming.

Feature changes flow from the netdev feature callbacks into `qlcnic_fix_features()` and `qlcnic_set_features()`. LRO is constrained by RX checksum state. Enabling/disabling LRO invokes `qlcnic_config_hw_lro()`; disabling LRO on 82xx also sends an LRO cleanup command.

CRB access first calls `qlcnic_pci_get_crb_addr_2M()`. Directly mapped registers are read/written immediately. Indirect registers take `ahw->crb_lock`, grab the CRB window lock, set the CRB window through `qlcnic_pci_set_crbwindow_2M()`, perform the access, and release both locks. Wider memory reads/writes validate 64-bit alignment and address ranges, then either use direct OCM windowed access or the memory-agent control registers with busy polling.

Shutdown/resume flow is thin but important. `qlcnic_82xx_shutdown()` detaches the netdev, cancels IDC work, brings the interface down, clears driver state, and enables wakeup if WOL is supported. `qlcnic_82xx_resume()` restarts firmware, brings the netdev back up when it was running, restores IP address programming, reattaches the netdev, and schedules firmware health polling.

## Dependencies

This file depends on Linux netdev, PCI, DMA, ethtool, VLAN, and MMIO primitives through `qlcnic.h` and `qlcnic_hdr.h`. It relies heavily on adapter state and ring structures defined outside this file, including `struct qlcnic_adapter`, `struct qlcnic_hardware_context`, `struct qlcnic_recv_context`, `struct qlcnic_host_tx_ring`, `struct qlcnic_mac_vlan_list`, and `struct qlcnic_filter`. It calls firmware/mailbox helpers such as `qlcnic_issue_cmd()`, `qlcnic_alloc_mbx_args()`, `qlcnic_free_mbx_args()`, `qlcnic_get_mac_address()`, `qlcnic_fw_cmd_set_mtu()`, and `qlcnic_start_firmware()`, which are declared through the driver headers and implemented elsewhere in the qlcnic driver.

## Integration Points

- `qlcnic_main.c` installs these routines into hardware and NIC operation tables for the 82xx adapter path and calls them during probe, open/close, suspend/resume, firmware reset, interrupt setup, and netdev feature changes.
- `qlcnic_io.c` shares the TX ring command mechanism with `qlcnic_send_cmd_descs()` and uses the MAC-learning/filter concepts maintained here.
- `qlcnic_init.c` uses the memory and ROM/CRB helpers indirectly while initializing hardware and loading firmware.
- Netdev callbacks integrate through `qlcnic_set_multi()`, `qlcnic_change_mtu()`, `qlcnic_fix_features()`, and `qlcnic_set_features()`.
- EtHTool and diagnostic paths integrate through coalescing, loopback, LED/beacon, CRB read/write, and board-info helpers.

## Risks

- `qlcnic_send_cmd_descs()` uses TX ring 0 for control descriptors and must maintain queue-space accounting, producer ordering, and locking; descriptor corruption can break both control and data-plane operation.
- Windowed CRB and memory-agent paths are sensitive to alignment, address-range validation, lock ordering, and busy-loop timeout behavior.
- MAC filter management mutates lists and hash tables while firmware requests can fail; partial programming failures can leave driver state divergent from hardware state.
- Promiscuous/allmulti decisions are tied to firmware filter capacities and eSwitch policy flags, so feature regressions can appear only under multicast-heavy, VLAN, or virtualized configurations.
- `qlcnic_config_bridged_mode()` toggles `QLCNIC_BRIDGE_ENABLED` after sending the request; failure handling needs care because the local flag can diverge if hardware rejects the command after side effects.
- Resume depends on firmware restart and address restoration; failures can leave the netdev attached but not fully operational unless callers propagate and handle errors.

## Test and Build Signals

- Build coverage should compile this file with the qlcnic driver enabled and catch missing prototypes, struct-field drift, and MMIO helper signature changes.
- Runtime signals include successful probe board-info logging, firmware command success logs, correct `ip link set promisc/allmulticast` behavior, LRO feature toggling through ethtool, MTU changes, VLAN multicast filtering, and clean suspend/resume.
- Diagnostic coverage should exercise CRB read/write, LED/beacon controls, loopback mode, and memory-agent access paths.
- Failure-path signals include DMA/device removal tests, firmware command timeouts, invalid CRB offsets, filter-table exhaustion counters, and firmware reset/recovery after TX timeout or heartbeat failure.
