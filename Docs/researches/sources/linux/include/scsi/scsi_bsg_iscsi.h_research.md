# Research: sources/linux/include/scsi/scsi_bsg_iscsi.h

## Purpose
`scsi_bsg_iscsi.h` defines the iSCSI transport BSG SGIO v4 message ABI shared by kernel and userspace. It currently focuses on host-class vendor messages.

## Important APIs/Data Structures
- `ISCSI_DEFAULT_BSG_TIMEOUT` sets the default request timeout.
- Message-code masks distinguish iSCSI BSG classes and host messages.
- `ISCSI_BSG_HST_VENDOR` identifies vendor-formatted host requests.
- `struct iscsi_bsg_host_vendor` carries a vendor ID and flexible vendor command payload.
- `struct iscsi_bsg_host_vendor_reply` carries a flexible vendor response payload.
- `struct iscsi_bsg_request` and `struct iscsi_bsg_reply` are the SGIO v4 request and response payloads.

## Control Flow
Userspace submits an SGIO v4 request with `msgcode` set to the supported iSCSI BSG operation. The transport decodes the request union, dispatches vendor payloads through the iSCSI transport BSG callback, and returns either a negative errno-like result or a packed SCSI result plus received reply length.

## Dependencies
The header includes `scsi/scsi.h` and uses fixed-width integer types and flexible arrays. Its comments refer to vendor ID formatting requirements from SCSI netlink.

## Integration Points
It integrates iSCSI host transport drivers with the block SCSI generic BSG path. The transport callback is declared in `scsi_transport_iscsi.h` as `bsg_request`.

## Risks
This is an ABI-facing header, so struct layout and message values must remain stable. Vendor payloads are opaque, so validation must occur in transport or driver code. Timeout units differ from many SG interfaces because the macro is based on `HZ`.

## Test/Build Signals
Build signals include kernel and userspace-compatible inclusion. Runtime signals include vendor BSG command routing, correct reply length reporting, and proper negative-error versus packed-SCSI-result handling.
