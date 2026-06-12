# Research: sources/linux/drivers/scsi/qla2xxx/qla_bsg.h

## Purpose

`qla_bsg.h` defines the userspace ABI payloads and vendor command numbers for qla2xxx BSG operations. It is the shared contract between the BSG request dispatcher in `qla_bsg.c` and user-space tooling that issues QLogic vendor-specific FC BSG commands.

## Important APIs/Data Structures

- Vendor command IDs include loopback, 84xx reset/update/management, IIDMA, FCP priority configuration, flash read/update, FRU version/status, I2C read/write, FX00 management, SerDes operations, flash update capabilities, BBCR data, private stats, D_Port diagnostics, EDIF management, driver attributes, host/target stats, host port management, mailbox passthrough, D_Port v2, and image validation.
- Vendor status values include `EXT_STATUS_OK`, generic errors, busy, invalid parameter, overrun/underrun, mailbox failure, buffer too small, no memory, device offline, not supported, invalid configuration, DMA error, timeout, D_Port-specific states, and image-validation failures.
- Loopback definitions identify internal/external loopback, command-sent values, ELS payload sizing, and option masks.
- 84xx management structures: `struct qla84_mgmt_param`, `struct qla84_msg_mgmt`, and `struct qla_bsg_a84_mgmt`.
- Addressing/config payloads: `struct qla_scsi_addr`, `struct qla_ext_dest_addr`, `struct qla_port_param`, and `struct qla_mbx_passthru`.
- FRU/SFP/I2C payloads: `struct qla_field_address`, `struct qla_field_info`, `struct qla_image_version`, `struct qla_image_version_list`, `struct qla_status_reg`, and `struct qla_i2c_access`.
- SerDes and flash capability payloads: `struct qla_serdes_reg`, `struct qla_serdes_reg_ex`, and `struct qla_flash_update_caps`.
- Diagnostic/status payloads: `struct qla_bbcr_data`, `struct qla_dport_diag`, `struct qla_dport_diag_v2`, `struct qla_active_regions`, and `struct qla_drv_attr`.

## Control Flow

This header is declarative. Runtime control flow is driven by `qla_bsg.c`, which reads `vendor_cmd[0]` and dispatches to handlers based on the command IDs defined here. The payload structs here determine how those handlers copy request data from scatter-gather buffers, call firmware/mailbox routines, and copy results back to reply payloads.

## Dependencies

- The file uses fixed-width kernel integer types and packing macros/attributes.
- It includes `qla_edif_bsg.h`, extending the BSG ABI for EDIF management.
- Command values must match the dispatcher switch in `qla_bsg.c` and any user-space tool that constructs QLogic vendor BSG requests.

## Integration Points

- `qla_bsg.c` consumes these command IDs and structures directly.
- `qla_attr.c` exposes `qla24xx_bsg_request()` through the FC transport template, making these ABI definitions reachable from the FC BSG interface.
- Firmware and adapter-family-specific management paths depend on these payload layouts for 84xx management, SerDes access, flash image status, D_Port diagnostics, and mailbox passthrough.
- The EDIF include means EDIF application management commands share the same BSG vendor namespace.

## Risks

- This is a user-visible binary ABI; changing command numbers, struct sizes, packing, or field order can break existing management tools.
- Several structures contain variable-length arrays or fixed buffer sizes; handlers must validate BSG payload lengths before copying.
- `struct qla_mbx_passthru` exposes broad mailbox input/output arrays, so the implementation must restrict unsafe operations elsewhere.
- Status codes mix transport success with vendor-specific failure information, so callers must inspect both `result` and `vendor_rsp[0]`.
- The header has spelling inconsistencies in comments, but the actual ABI names and constants are stable identifiers and should not be renamed casually.

## Test/Build Signals

- Build signals are successful compilation of `qla_bsg.c` and any EDIF BSG users with this header.
- ABI tests should check `sizeof()` and field offsets for packed structs used by user space.
- Dispatcher tests should verify every command constant expected by user tooling is handled or intentionally returns unsupported.
- Negative tests should cover too-small request/reply payloads, unknown command IDs, unsupported hardware families, and mailbox/firmware failure status propagation.

