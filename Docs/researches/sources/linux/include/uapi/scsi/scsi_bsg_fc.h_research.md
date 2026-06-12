# Research: sources/linux/include/uapi/scsi/scsi_bsg_fc.h

## Purpose
This header defines the Fibre Channel transport BSG (block SCSI generic) UAPI for sending FC transport management requests through SG_IO v4. It describes host-level and remote-port-level ELS, CT, rport add/delete, and vendor-specific messages.

## Important APIs and Data Structures
Message classes use `FC_BSG_HST_MASK`, `FC_BSG_RPT_MASK`, and concrete message codes such as `FC_BSG_HST_ADD_RPORT`, `FC_BSG_HST_DEL_RPORT`, `FC_BSG_HST_ELS_NOLOGIN`, `FC_BSG_HST_CT`, `FC_BSG_HST_VENDOR`, `FC_BSG_RPT_ELS`, and `FC_BSG_RPT_CT`. Request payloads include `fc_bsg_host_add_rport`, `fc_bsg_host_del_rport`, `fc_bsg_host_els`, `fc_bsg_host_ct`, `fc_bsg_host_vendor`, `fc_bsg_rport_els`, and `fc_bsg_rport_ct`.

The top-level ABI containers are packed `struct fc_bsg_request` and `struct fc_bsg_reply`. CT/ELS completion details are represented by `struct fc_bsg_ctels_reply`, with status codes such as `FC_CTELS_STATUS_OK`, `FC_CTELS_STATUS_REJECT`, `FC_CTELS_STATUS_P_RJT`, and busy variants.

## Control Flow
A userspace caller places an `fc_bsg_request` in the SG_IO v4 request/CDB area, selects a host or rport message code, provides any send payload through the SG buffers, and receives `fc_bsg_reply` plus optional reply payload. Drivers dispatch by `msgcode`, perform the FC operation, then set `result`, `reply_payload_rcv_len`, and either vendor reply data or CT/ELS reject details.

## Dependencies
It includes `linux/types.h` and depends conceptually on FC ELS/CT payload definitions from `fc_els.h`, `fc_gs.h`, and `fc_ns.h`, plus vendor ID formatting from `scsi_netlink.h`. The timeout macro references `HZ`, so kernel-facing consumers need the usual kernel time context.

## Integration Points
This is the userspace management entry point for FC host adapters, often exposed under BSG device nodes. It bridges FC frame-level definitions to SCSI generic transport commands and allows tools to send fabric name-server CT requests, login/logout ELS commands, and vendor extensions.

## Risks
The ABI uses packed top-level request layout and unions; changing field order breaks userspace. Three-byte FC port IDs are documented as big-endian byte arrays and must not be treated as native integers. `fc_bsg_ctels_reply` deliberately allows reject information to appear either in the receive payload or in the reply structure, so clients must handle both paths. Flexible vendor payloads depend on caller-provided buffer sizes.

## Test and Build Signals
Tests should compile a userspace SG_IO v4 client against the header, validate `msgcode` class masking, and exercise host ELS, rport ELS, CT accept, CT reject, and transport reject paths. Static ABI checks should include `offsetof` for the `msgcode`, union payload, `result`, and `reply_payload_rcv_len` fields.
