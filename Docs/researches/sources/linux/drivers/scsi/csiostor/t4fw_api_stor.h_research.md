# Research: sources/linux/drivers/scsi/csiostor/t4fw_api_stor.h

## Purpose
`t4fw_api_stor.h` defines Chelsio T4 storage firmware opcodes, command layouts, work-request layouts, event values, and bitfield helpers for FCoE and iSCSI-related firmware interactions. In this subset it is primarily consumed by `csiostor` SCSI and WR construction code.

## Important APIs/Data Structures
- Storage WR opcodes include `FW_RDEV_WR`, `FW_FCOE_ELS_CT_WR`, `FW_SCSI_WRITE_WR`, `FW_SCSI_READ_WR`, `FW_SCSI_CMD_WR`, and `FW_SCSI_ABRT_CLS_WR`.
- FCoE command opcodes include resource info, link, VNP, service parameters, stats, and FCF commands.
- `struct fw_rdev_wr` carries remote-device events for both FCoE and iSCSI unions.
- `struct fw_fcoe_els_ct_wr` describes ELS/CT request/response DMA layout.
- SCSI WR structures `fw_scsi_write_wr`, `fw_scsi_read_wr`, `fw_scsi_cmd_wr`, and `fw_scsi_abrt_cls_wr` define the exact fields filled by `csio_scsi.c`.
- `struct fw_fcoe_stats_cmd` contains unioned control, port, FCF, PCB, and SCB statistics.
- Bitfield macros extract or compose flow IDs, rport attributes, immediate lengths, link/FCF identifiers, sub-opcodes, and stats selectors.

## Control Flow
This header has no executable control flow. It supplies the binary ABI used when host code constructs firmware mailbox commands and work requests. For SCSI I/O, host code chooses one of the SCSI WR opcodes, fills flow ID, cookie, IQ ID, timeout, protocol-specific FCoE fields, response DMA address/length, transfer counts, and immediate FCP command data. Abort/close requests use `fw_scsi_abrt_cls_wr` with a target cookie and sub-opcode.

## Dependencies
- Kernel fixed-width big-endian types such as `__be16`, `__be32`, and `__be64`.
- Base firmware command framing from the broader Chelsio firmware API headers included elsewhere.
- Consumers must use CPU/endian conversion helpers before writing multi-byte fields.

## Integration Points
- `csio_scsi.c` uses SCSI WR layouts and SCSI abort/close macros directly.
- Rnode, lnode, and firmware-event handling code uses remote-device event enums, rport type values, and link/status command layouts.
- WR status extraction in `csio_wr.h` relies on common firmware command header positioning, while this header defines the storage WR opcodes found at that position.

## Risks
- These structures are firmware ABI; padding, field size, or endian changes can break hardware communication.
- Several fields are unioned between FCoE and iSCSI meanings, requiring callers to select the correct protocol-specific substructure.
- Bitfield macros do not mask input values before shifting in many setter cases; callers must provide bounded values.
- Comments and values must match firmware revisions; stale enum values would be difficult to diagnose from host-side symptoms alone.

## Test/Build Signals
- Build signals include successful compilation of all consumers using these layouts and macros.
- Runtime signals include firmware accepting SCSI, FCoE link/VNP, stats, and rdev WRs without invalid opcode or malformed length errors.
- ABI review should compare struct sizes and field offsets against the firmware specification for the targeted adapter generation.
