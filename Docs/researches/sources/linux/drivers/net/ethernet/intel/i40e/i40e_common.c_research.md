# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_common.c

## Purpose

`i40e_common.c` implements shared hardware and firmware operations for the i40e driver. It wraps Admin Queue commands, initializes shared hardware state, handles PF reset and hardware cleanup, reads firmware/NVM/link/capability data, configures PHY/MAC/VSI/switch resources, manages filters, exposes debug and register access helpers, controls LEDs, reads and writes PHY/RX-control registers, and loads or rolls back DDP profiles.

## Important APIs and Data Structures

- Hardware identification and initialization: `i40e_set_mac_type()`, `i40e_init_shared_code()`, `i40e_set_pci_config_data()`.
- AdminQ basics: `i40e_debug_aq()`, `i40e_check_asq_alive()`, `i40e_aq_queue_shutdown()`, `i40e_aq_get_firmware_version()`, `i40e_aq_send_driver_version()`.
- RSS wrappers: `i40e_aq_get_rss_lut()`, `i40e_aq_set_rss_lut()`, `i40e_aq_get_rss_key()`, `i40e_aq_set_rss_key()`.
- MAC, reset, and queue helpers: `i40e_get_mac_addr()`, `i40e_get_port_mac_addr()`, `i40e_aq_mac_address_write()`, `i40e_pf_reset()`, `i40e_clear_hw()`, `i40e_pre_tx_queue_cfg()`, `i40e_clear_pxe_mode()`.
- Link and PHY APIs: `i40e_aq_get_phy_capabilities()`, `i40e_aq_set_phy_config()`, `i40e_set_fc()`, `i40e_aq_get_link_info()`, `i40e_update_link_info()`, `i40e_get_link_status()`, loopback/debug/interrupt-mask helpers, clause 22/45 MDIO access, and AQ PHY-register access.
- Switch/VSI/VEB APIs: add/get/update VSI, promiscuous modes, default VSI selection, switch config, VEB add/query/delete.
- Filters and tunnels: MAC/VLAN add/remove with v2 AQ status variants, control packet filters, cloud filters including big-buffer variants, UDP tunnel add/delete, filter-control programming.
- NVM and capabilities: `i40e_aq_read_nvm()`, `i40e_aq_erase_nvm()`, `i40e_aq_update_nvm()`, `i40e_aq_discover_capabilities()`, and internal `i40e_parse_discover_capabilities()`.
- DCB/LLDP/scheduler: LLDP MIB get/set/start/stop/config events, CEE DCB config, DCB updated notification, Tx scheduler bandwidth commands, partition bandwidth.
- Debug/DDP: debug register read/write/dump, alternate RAM reads, DDP write/list, package segment search, profile validation/write/rollback.

## Control Flow

Most functions follow a common AdminQ wrapper pattern: fill a `libie_aq_desc` with an opcode from `i40e_adminq_cmd.h`, obtain the typed command overlay with `libie_aq_raw()`, populate little-endian fields, set descriptor flags for direct or indirect buffers, call `i40e_asq_send_command()` or an atomic variant, and then copy completion fields into caller-owned structures on success.

Initialization starts by classifying the device id in `i40e_set_mac_type()`. `i40e_init_shared_code()` accepts only XL710/X722-style MACs, marks link info stale, reads port and PF id from registers, and initializes NVM. Firmware and capability discovery then use AdminQ wrappers to populate hardware state such as firmware versions, function capabilities, RSS resources, RDMA support, DCB support, MSI-X counts, valid functions, and partition metadata.

PF reset first waits for global reset steady state, waits for firmware core/global modules to load, optionally triggers PF software reset, handles a global reset detected during polling, and clears PXE mode at the end. Hardware cleanup disables interrupts, resets interrupt linked lists, pre-disables Tx queues, then disables Tx/Rx queue controls.

Link/PHY flow reads capabilities, sets flow control by preserving current PHY settings while changing pause bits, updates link info, maps PHY types to media types, derives current flow-control mode from link response bits, and refreshes FEC/module information when media is available. PHY access can use direct MDIO clause 22/45 register sequences or newer AQ PHY-register commands depending on capabilities.

Switch and VSI flow builds AdminQ commands around SEIDs and VSI context buffers. Add/get/update VSI commands transfer `struct i40e_vsi_context` info buffers. Promiscuous mode helpers set precise valid flags, with API-version checks for RX-only behavior. VEB and switch config helpers manage topology and VLAN tag settings.

Filter flow validates inputs, prepares indirect MAC/VLAN buffers, sets large-buffer flags when needed, and uses atomic AdminQ sends for operations that must complete without normal scheduling interference. Cloud filter big-buffer helpers adjust Geneve tenant id layout before submission. Filter-control programming validates FCoE/PE sizes against register limits and writes PF queue-filter control through RX-control accessors.

DDP flow validates a profile's track id, supported device table, and section types. Writing a profile executes AQ sections first, marks them rollback AQ sections, and writes MMIO sections through `i40e_aq_write_ddp()`. Rollback validates rollback sections and writes rollback MMIO sections in reverse order.

## Dependencies

- Includes virtchnl, bitfield, delay, etherdevice, PCI, and local AdminQ/device/register/prototype headers.
- Relies heavily on `i40e_adminq_cmd.h` for opcodes, command structures, flags, and firmware ABI constants.
- Uses register macros and `rd32`/`wr32` for direct hardware access.
- Uses AdminQ send helpers, NVM helpers, capability bitsets, debug helpers, endian conversion, `FIELD_PREP`/`FIELD_GET`, and kernel sleep/delay APIs.
- Depends on `libie` AdminQ descriptor types and error codes such as `LIBIE_AQ_FLAG_BUF`, `LIBIE_AQ_FLAG_RD`, `LIBIE_AQ_FLAG_LB`, `LIBIE_AQ_RC_EAGAIN`, and `LIBIE_AQ_RC_EBUSY`.

## Integration Points

- This file is the shared implementation behind many prototypes used by PF setup, netdev operations, ethtool-style link reporting, SR-IOV/VF messaging, RDMA client support, DCB/LLDP management, NVM update flows, and DDP package loading.
- `i40e_client.c` calls VSI context and VF messaging wrappers from here.
- AdminQ command definitions from `i40e_adminq_cmd.h` and register definitions from `i40e_register.h` meet in this file: most operations translate high-level driver state into firmware descriptors or direct MMIO writes.
- Capability parsing configures downstream feature decisions, such as RDMA availability, LLDP persistence support, AQ PHY access, 802.1ad switch tags, FCoE disablement in NPAR/Flex10 modes, and partition numbering.

## Risks

- Many wrappers depend on precise descriptor flags and buffer lengths; missing `LIBIE_AQ_FLAG_RD`, `LIBIE_AQ_FLAG_LB`, or `datalen` setup can cause firmware rejection or partial transfers.
- Some functions read response fields only on success, but others update caller-visible data such as `*data_size` regardless of status; callers must understand each contract.
- Reset and hardware cleanup directly manipulate queues and interrupts; incorrect capability counts or base queue values can affect unrelated queues or VFs.
- Capability parsing reads hardware registers and NVM while populating shared `hw` fields; failures in those auxiliary reads can leave derived fields such as `num_ports`, `partition_id`, or OCP handling incomplete.
- DDP profile processing mutates section types after executing AQ sections, so callers must treat package/profile memory as writable and stateful.
- PHY and RX-control accessors have fallback paths between AQ and direct register access; behavior changes with firmware API version and MAC type, which can hide bugs until tested across XL710 and X722 devices.

## Test and Build Signals

- Build coverage should compile all AdminQ wrappers against `i40e_adminq_cmd.h` layout checks and local prototypes.
- Hardware smoke tests should cover device identification, NVM initialization, PF reset, queue cleanup, PXE clearing, firmware version reporting, and MAC address reads.
- Link tests should exercise link up/down reporting, flow-control changes, FEC/module updates, PHY capability reads, and both AQ and MDIO PHY-register paths where hardware supports them.
- Feature tests should cover VSI add/update, promiscuous modes, MAC/VLAN add/remove including v2 AQ status handling, cloud filters, UDP tunnels, LLDP/DCB commands, and Tx scheduler bandwidth commands.
- NVM and DDP paths need negative tests for invalid offsets, unsupported devices, invalid track ids, wrong rollback/original section types, and firmware-reported error offsets.
- Debug builds with AdminQ debug masks can validate descriptor and buffer logging without changing command behavior.
