# Research: sources/linux/fs/smb/smbdirect/pdu.h

## Purpose
Defines the SMB Direct wire protocol constants and packed PDU structures used during negotiation and data transfer.

## Important APIs/data structures
- `SMBDIRECT_V1` is the supported protocol version.
- `SMBDIRECT_MIN_RECEIVE_SIZE` and `SMBDIRECT_MIN_FRAGMENTED_SIZE` encode minimum values from MS-SMBD.
- `struct smbdirect_negotiate_req` contains version range, requested credits, preferred send size, max receive size, and max fragmented size.
- `struct smbdirect_negotiate_resp` contains version range, negotiated version, requested/granted credits, NT status, max read-write size, and size limits.
- `struct smbdirect_data_transfer` contains credit exchange fields, flags, remaining data length, data offset, data length, padding, and payload buffer.
- `SMBDIRECT_FLAG_RESPONSE_REQUESTED` marks keepalive/immediate-response requests.

## Control flow
The header has no executable control flow. It shapes parsing and construction in `accept.c`, `connect.c`, and `connection.c`: negotiation request/response fields are validated before moving to connected state, and data-transfer fields drive credit accounting, keepalive responses, fragmentation, and receive reassembly.

## Dependencies
The header depends on Linux fixed-width endian types such as `__le16`, `__le32`, and `__u8` being available through includers. Structures are marked `__packed` to match network layout.

## Integration points
`internal.h` includes this header for all SMB Direct implementation files. `accept.c` and `connect.c` use negotiation PDUs. `connection.c` uses the data-transfer PDU for normal send and receive. Debug output uses `SMBDIRECT_V1`.

## Risks
Any field layout or size change is wire-protocol visible and would break interoperability. The data-transfer constants distinguish minimum header size and payload offset; send and receive code must keep using aligned offsets consistent with this header. Endian conversion is the responsibility of callers, so direct field comparisons without conversion would be a bug.

## Test/build signals
Build signals are packed structure offsets and successful inclusion through `internal.h`. Runtime signals are successful negotiation with SMB Direct peers, rejection of invalid versions/sizes/credits, and correct parsing of data-transfer payload lengths and offsets.
