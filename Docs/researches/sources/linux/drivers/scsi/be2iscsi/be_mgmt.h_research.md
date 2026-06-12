# Research: sources/linux/drivers/scsi/be2iscsi/be_mgmt.h

## Purpose

`be_mgmt.h` defines the management-command interface for the `be2iscsi` driver. It exposes firmware management function prototypes, management request/response wire structures, controller/HBA attribute layouts, endpoint state, flash command constants, network constants, and ICD invalidation command formats shared between `be_mgmt.c`, `be_main.c`, and other driver files.

## Important APIs/Data Structures

The main exported management APIs include `mgmt_open_connection()`, `mgmt_vendor_specific_fw_cmd()`, `beiscsi_mgmt_invalidate_icds()`, initiator-name retrieval, DHCP/static IP/gateway/VLAN/interface/NIC configuration, boot-session operations, sysfs display functions, connection offload helpers, connection invalidate/upload commands, EQ delay modification, and firmware-session logout.

`struct beiscsi_endpoint` is the central endpoint management object. It tracks the owning HBA, optional driver connection, open-iscsi endpoint object, destination IP type/address/port, endpoint CID, firmware session handle, and CID validity.

ICD invalidation uses `struct invldt_cmd_tbl`, `struct invldt_cmds_params_in`, `struct invldt_cmds_params_out`, and `union be_invldt_cmds_params`. These structures cap invalidation batches at `BE_INVLDT_CMD_TBL_SZ` and pair firmware ICD indexes with CIDs.

Controller attribute structures include `struct mgmt_hba_attributes`, `struct mgmt_controller_attributes`, and their command request/response wrappers. They model firmware-reported versions, supported modes, controller identity, PCI identity, firmware status, MTU, features, generation, and future expansion fields.

Flash vendor bsg operations use `struct be_bsg_vendor_cmd` plus `BEISCSI_WRITE_FLASH` and `BEISCSI_READ_FLASH`. Network constants include IP action add/delete and IPv4/IPv6 byte lengths.

## Control Flow

The header itself has no executable flow, but it defines the management contracts used at runtime. Open-iSCSI endpoint connection code allocates/fills a `struct beiscsi_endpoint`, then calls `mgmt_open_connection()` to submit the firmware TCP connect/offload command. SCSI EH code fills `struct invldt_cmd_tbl` entries and calls `beiscsi_mgmt_invalidate_icds()`. Interface configuration code calls the DHCP/static/gateway/VLAN helpers declared here. Boot discovery starts with `beiscsi_boot_get_shandle()` or `__beiscsi_boot_get_shandle()` and proceeds through the declared boot session helpers.

## Dependencies

The header includes `scsi/scsi_bsg_iscsi.h`, `be_iscsi.h`, and `be_main.h`, so it depends on SCSI bsg request types, iSCSI driver connection/session definitions, and the core HBA/task structures. Its request/response structures embed `struct be_cmd_req_hdr` and `struct be_cmd_resp_hdr`, so it also depends on command definitions reachable through included driver headers.

## Integration Points

`be_mgmt.h` is the bridge between the main IO/control driver and management-command implementation. `be_main.c` uses it for SCSI EH invalidation, bsg forwarding, boot sysfs helpers, connection offload/invalidate/upload, EQ delay work, and sysfs display hooks. Other iSCSI-facing driver code uses the interface and endpoint helpers to implement transport parameter changes and endpoint lifecycle.

The `ISCSI_GET_PDU_TEMPLATE_ADDRESS` macro ties management connection-open commands to DMA memory allocated and indexed by `be_main.c`, specifically the global PDU template memory descriptor.

## Risks

The management structures are packed firmware ABI definitions. Layout, size, and endian expectations must remain synchronized with firmware command handling. Adding fields or changing types without firmware ABI review could corrupt commands or responses.

The header has duplicate/overlapping size constants such as `BE_INVLDT_CMD_TBL_SZ`, which must stay compatible with command-per-LUN assumptions from `be_main.h`. `struct beiscsi_endpoint` contains both firmware and libiscsi state, so lifecycle misuse can leave stale CIDs or firmware handles.

`ISCSI_GET_PDU_TEMPLATE_ADDRESS` references `phba` implicitly rather than through its formal macro parameters, which makes it sensitive to caller variable names and harder to reuse safely.

## Test/Build Signals

Build signals include all prototypes matching their definitions in `be_mgmt.c`/`be_main.c`, packed structure sizes accepted by firmware command code, and no missing command-header types. Runtime signals include successful endpoint connect/offload, interface parameter changes, boot-session discovery, sysfs display reads, bsg vendor command handling, and SCSI EH invalidation using the declared command table structures.
