# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ctx.c

## Purpose

This file implements firmware mailbox command plumbing and host/firmware context management for qlcnic. It allocates mailbox argument arrays, issues 82xx CDRP commands, creates and destroys RX/TX firmware contexts, allocates DMA rings, configures interrupts, and exposes mailbox helpers for NIC partition, PCI, MAC, eSwitch, and statistics operations.

## Important APIs/Data Structures

- `qlcnic_mbx_tbl` maps mailbox command IDs to input and output argument counts. `qlcnic_82xx_alloc_mbx_args()` uses it to allocate `struct qlcnic_cmd_args` request/response arrays.
- `qlcnic_82xx_issue_cmd()` serializes CDRP access with `qlcnic_api_lock()`, writes the command signature and arguments to CRB registers, polls for firmware response, maps response codes, dumps failed mailboxes, and reads response arguments.
- `qlcnic_82xx_fw_cmd_create_rx_ctx()` and `qlcnic_82xx_fw_cmd_create_tx_ctx()` build DMA-backed host request/response blocks, submit create-context commands, and map firmware-returned CRB offsets into host ring producer/consumer/interrupt registers.
- `qlcnic_fw_create_ctx()` and `qlcnic_fw_destroy_ctx()` sequence interrupt configuration, RX context creation, per-TX-ring context creation, teardown, and the `__QLCNIC_FW_ATTACHED` state bit.
- NIC/eSwitch helpers include `qlcnic_82xx_get_mac_address()`, `qlcnic_82xx_get_nic_info()`, `qlcnic_82xx_set_nic_info()`, `qlcnic_82xx_get_pci_info()`, `qlcnic_config_port_mirroring()`, `qlcnic_get_port_stats()`, `qlcnic_get_mac_stats()`, `qlcnic_get_eswitch_stats()`, `qlcnic_clear_esw_stats()`, `qlcnic_config_switch_port()`, and `qlcnic_get_eswitch_port_config()`.

## Control Flow

- Mailbox commands begin by allocating metadata-sized argument arrays, filling request slots, issuing the command, interpreting return codes, then freeing the arrays. Commands that exchange larger structs allocate coherent DMA memory and pass its physical address split by `MSD()` and `LSD()`.
- RX context creation allocates host request and card response buffers, fills capabilities, RDS and SDS ring descriptors, submits `QLCNIC_CMD_CREATE_RX_CTX`, then copies firmware-returned producer/consumer/interrupt CRB addresses and context ID into `adapter->recv_ctx`.
- TX context creation resets software producer/consumer state, allocates request/response buffers, fills capabilities and CDS ring DMA state, chooses MSI-X index when multi-TX is enabled, submits `QLCNIC_CMD_CREATE_TX_CTX`, and records firmware context ID and CRB addresses.
- Hardware resource allocation first allocates TX hardware-consumer memory and TX descriptors, then RDS descriptors, then SDS descriptors. Any allocation failure unwinds through `qlcnic_free_hw_resources()`.
- eSwitch configuration validates management privilege, reads current port config, modifies bitfields for defaults/add VLAN/delete VLAN, issues firmware configuration, and exposes the decoded config to callers.

## Dependencies

- Includes `qlcnic.h`; it relies on many structs defined in the main qlcnic headers, including adapter, hardware context, command args, mailbox metadata, RX/TX context request/response layouts, ring structs, NIC info, PCI info, eSwitch config, and statistics structs.
- Uses DMA coherent allocation/freeing, PCI function reset, CRB read/write macros, mailbox register constants from `qlcnic_hdr.h`, endian conversion helpers, and netdev/device logging.
- Integrates with 83xx paths through `qlcnic_83xx_config_intrpt()`, `qlcnic_83xx_check()`, loopback diagnostic state, and 83xx-specific interrupt configuration.
- Integrates with 82xx multi-TX through `qlcnic_82xx_mq_intrpt()`, `qlcnic_check_multi_tx()`, and `QLCNIC_CMD_MQ_TX_CONFIG_INTR`.

## Integration Points

- Open/up paths consume `qlcnic_alloc_hw_resources()` and `qlcnic_fw_create_ctx()` to establish host rings and firmware contexts before data path operation.
- Stop/down paths consume `qlcnic_fw_destroy_ctx()` and `qlcnic_free_hw_resources()` to destroy firmware contexts and release DMA allocations.
- Ettool and management paths call the statistics and eSwitch/NIC-info helpers to read MAC counters, eSwitch counters, port config, and partition information.
- VNIC and NPAR setup depends on `qlcnic_get_nic_info()`, `qlcnic_set_nic_info()`, and `qlcnic_get_pci_info()` behavior implemented here for 82xx-style mailbox commands.
- Interrupt setup for MSI-X/multi-TX is coordinated with firmware through `qlcnic_82xx_config_intrpt()`.

## Risks

- `qlcnic_82xx_alloc_mbx_args()` returns success even if a command type is not found in `qlcnic_mbx_tbl`, leaving zeroed request/response counts for unsupported calls.
- Context creation has multiple DMA allocations and firmware interactions; errors must free both request and response buffers and destroy already-created contexts.
- Ring and interrupt CRB addresses are firmware-provided offsets added to `ahw->pci_base0`; bad firmware responses or wrong mode checks can cause invalid MMIO access later.
- Management-only checks protect eSwitch operations. Bypassing those checks would allow non-management functions to alter partition or switch state.
- Statistics helpers return sentinel or partial values when firmware commands fail, so callers must not assume all counters are valid.

## Test/Build Signals

- Build signal: mailbox command IDs in `qlcnic_mbx_tbl` must match the command wrappers' expected argument indices.
- Runtime context signal: successful RX/TX context creation logs context IDs and states, and `__QLCNIC_FW_ATTACHED` becomes set.
- Teardown signal: context destroy commands should run once per attached RX/TX context and clear interrupt configuration for MSI-X multi-TX paths.
- Failure signal: "command timeout", "CDRP command failed", failed RX/TX context creation logs, invalid function counts from PCI info, and eSwitch privilege errors identify mailbox or firmware-contract failures.
