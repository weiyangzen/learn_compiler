# Research: sources/linux/fs/smb/server/smb2misc.c

## Purpose
Provides SMB2 request validation and length/credit accounting helpers before command dispatch.

## Important APIs/Data Structures
- `smb2_req_struct_sizes`: expected fixed parameter `StructureSize2` per SMB2 command.
- `has_smb2_data_area`: identifies commands with variable data areas.
- `smb2_get_data_area_len`: extracts variable buffer offset and length based on command-specific fields.
- `smb2_calc_size`: computes expected SMB2 message length from header, fixed area, and variable area.
- Request length helpers for query info, set info, read, write, query directory, and ioctl.
- `smb2_validate_credit_charge`: checks request credit charge against payload/expected response size, max credits, granted credits, and outstanding credits.
- `ksmbd_smb2_check_message`: top-level SMB2 PDU validation entry point.
- `smb2_negotiate_request`: forwards SMB2 negotiate handling to common negotiation logic.

## Control Flow
`ksmbd_smb2_check_message` obtains the current compound PDU, validates NextCommand bounds, rejects server-to-client flags, checks header and command structure sizes, calculates the expected message length, allows specific padding/negotiation exceptions, and finally validates credit charge when large MTU capability is active. Data-area length extraction uses a command switch because SMB2 commands store offsets and lengths in different fields.

## Dependencies
- `glob.h`, `smb_common.h`, SMB2 status constants, session header, and `connection.h`.
- SMB2 PDU structures and constants from included SMB common/PDU headers.
- Connection credit state protected by `conn->credits_lock`.

## Integration Points
- `server.c` calls dialect validation through `ksmbd_verify_smb_message` before dispatch.
- SMB2 command handlers rely on successful validation before trusting offsets such as create contexts.
- Credit accounting interacts with `conn->total_credits`, `outstanding_credits`, and dialect max credit values from `smb2ops.c`.
- Negotiation routes through `ksmbd_smb_negotiate_common`.

## Risks
- This file validates untrusted network input; integer overflow, offset overlap, or missing command-specific checks can expose parsing bugs.
- Credit accounting updates `outstanding_credits`; mismatches can throttle valid clients or allow excessive parallelism.
- Padding exceptions are interop-sensitive and can mask malformed lengths if widened carelessly.
- Compound request handling depends on correct `next_smb2_rcv_hdr_off` and `NextCommand` arithmetic.

## Test/Build Signals
- Build catches SMB2 PDU field or command enum drift.
- Protocol fuzzing and malformed SMB2 request tests should target offsets, lengths, compound chains, structure sizes, and credit charges.
- Interop tests with clients that pad compound/final PDUs validate accepted padding exceptions.
- Large read/write/ioctl tests validate credit-charge enforcement.
