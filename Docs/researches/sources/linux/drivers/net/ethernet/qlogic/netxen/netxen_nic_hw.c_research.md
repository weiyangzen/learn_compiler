# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.c

## Purpose
- Implements low-level NetXen/QLogic NIC hardware operations: CRB register access, PCI memory windowing, MAC/multicast programming, firmware command submission, MTU/link helpers, flash MAC reads, board information decoding, WoL support, and firmware minidump capture.
- Splits behavior by hardware revision. P2 uses the 128 MB PCI mapping and direct NIU register programming; P3 uses the 2 MB map, CRB indirect windows, firmware commands, and richer diagnostic/minidump support.

## Important APIs/Data Structures
- `netxen_setup_hwops()` installs revision-specific function pointers in `struct netxen_adapter`, including `crb_read`, `crb_write`, `pci_mem_read`, `pci_mem_write`, `set_multi`, `set_promisc`, `macaddr_set`, and `set_mtu`.
- `crb_128M_2M_map` and `crb_hub_agt` translate internal CRB blocks into 2 MB PCI window addresses for P3-style access.
- `netxen_send_cmd_descs()` queues one or more firmware command descriptors through the Tx command ring while honoring `netxen_tx_avail()`, queue stop/wake rules, and producer updates.
- Public helper APIs exported to the rest of the driver include `netxen_pcie_sem_lock()`, `netxen_pcie_sem_unlock()`, `netxen_config_intr_coalesce()`, `netxen_config_hw_lro()`, `netxen_config_bridged_mode()`, `netxen_config_rss()`, `netxen_config_ipaddr()`, `netxen_linkevent_request()`, `netxen_send_lro_cleanup()`, `netxen_nic_change_mtu()`, `netxen_get_flash_mac_addr()`, `netxen_p3_get_mac_addr()`, `netxen_get_ioaddr()`, `netxen_nic_get_board_info()`, `netxen_nic_set_link_parameters()`, `netxen_nic_wol_supported()`, and `netxen_dump_fw()`.
- Minidump code consumes `struct netxen_minidump_template_hdr` plus typed minidump entries such as CRB, memory, ROM, cache, OCM, mux, and queue entries.

## Control Flow
- Initialization callers first map BARs, then call `netxen_setup_hwops()` so later code can use abstract adapter operations instead of checking revision on every access.
- CRB access chooses a direct mapped address when possible; otherwise it takes `ahw.crb_lock`, programs the CRB window register, performs `readl()` or `writel()`, and unlocks.
- PCI memory reads and writes require 64-bit alignment. OCM may use direct access, while DDR/QDR paths use MIU/SIU test-agent registers and poll `TEST_AGT_CTRL` until busy clears.
- P2 multicast state is programmed directly into NIU unicast/multicast tables and promiscuous/all-multicast bits. P3 multicast state is mirrored in `adapter->mac_list` and synchronized to firmware with add/delete MAC commands plus a vport miss mode.
- Firmware feature commands build `nx_nic_req_t`, encode an opcode and port in `req_hdr`, fill request words, and submit through `netxen_send_cmd_descs()`.
- Minidump capture calculates the data size from the selected capture mask, allocates a capture buffer, copies the template header, and walks template entries dispatching each entry type to the corresponding reader/control helper.

## Dependencies
- Includes Linux MMIO, slab, IP, and driver headers `netxen_nic.h` and `netxen_nic_hw.h`.
- Depends heavily on register macros, descriptor formats, ring helpers, firmware opcodes, revision predicates, and adapter fields declared outside this file.
- Uses kernel DMA/MMIO APIs (`readl`, `writel`, `readq`, `writeq`, `ioremap`, `iounmap`) and netdev helpers for multicast list traversal, MAC validation/comparison, and carrier state.

## Integration Points
- `netxen_nic_main.c` calls the setup, board-info, link, MTU, feature, WoL, and minidump routines during probe, open/close, sysfs, health recovery, and shutdown paths.
- `netxen_nic_init.c` and firmware startup paths rely on the PCI memory access methods selected here to copy bootloader/firmware images and initialize hardware.
- Netdevice operations route `ndo_set_rx_mode`, `ndo_set_mac_address`, and `ndo_change_mtu` through function pointers initialized here.
- Diagnostic sysfs access in `netxen_nic_main.c` depends on `netxen_get_ioaddr()`, `netxen_pci_camqm_read_2M()`, `netxen_pci_camqm_write_2M()`, and adapter memory read/write callbacks.

## Risks
- Windowed CRB and memory accesses are sensitive to address translation, revision checks, and lock ordering; a wrong range can hit invalid hardware addresses or corrupt the active window.
- `netxen_send_cmd_descs()` shares the normal Tx ring, so command submission can fail when the adapter is down or the ring is full.
- P3 MAC list management allocates with `GFP_ATOMIC` and sends firmware commands during list updates; failures can leave software and firmware filtering state partially synchronized.
- Minidump parsing trusts template metadata enough to walk variable-sized entries; malformed template sizes or masks can truncate captures or mark entries invalid.
- Some functions return `-EIO` or `-1` inconsistently for hardware failures, so callers must handle both driver-local and kernel errno conventions.

## Test/Build Signals
- Compile coverage must include both P2 and P3 code paths because `netxen_setup_hwops()` selects different callbacks and access helpers.
- Runtime signals include successful board-info reads, valid MAC address retrieval, correct MTU/link reporting, interrupt coalescing/RSS/LRO firmware command acceptance, and working diagnostic sysfs reads in diag mode.
- Failure logs include invalid CRB offsets, test-agent timeouts, firmware command submission errors, unsupported board types, invalid minidump templates, and WoL/flash read failures.
