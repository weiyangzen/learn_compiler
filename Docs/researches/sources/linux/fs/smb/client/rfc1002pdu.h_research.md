# Research: sources/linux/fs/smb/client/rfc1002pdu.h

## Purpose
This header defines the minimal RFC 1001/1002 NetBIOS Session Service packet layout used by the CIFS client transport. It covers session message framing, session setup responses, keepalives, retarget responses, and negative session errors.

## Important APIs/Data Structures
- `RFC1002_SESSION_MESSAGE`, `RFC1002_SESSION_REQUEST`, `RFC1002_POSITIVE_SESSION_RESPONSE`, `RFC1002_NEGATIVE_SESSION_RESPONSE`, `RFC1002_RETARGET_SESSION_RESPONSE`, and `RFC1002_SESSION_KEEP_ALIVE` name session packet types.
- `RFC1002_LENGTH_EXTEND` marks the high length bit for frames larger than 64 KiB.
- `struct rfc1002_session_packet` is a packed, big-endian frame header plus a union for request, retarget, and negative-response trailers.
- Negative-response constants such as `RFC1002_NOT_LISTENING_CALLED`, `RFC1002_NOT_PRESENT`, and `RFC1002_INSUFFICIENT_RESOURCE` describe NetBIOS session setup failures.
- `DEFAULT_CIFS_CALLED_NAME` is the conventional called NetBIOS name used by CIFS.

## Control Flow
The header has no executable control flow. Transport code constructs or interprets the four-byte RFC1002 header first, then selects the relevant union member based on the `type` field. Session-message packets carry an SMB/CIFS header in their trailer; positive responses and keepalives have no trailer.

## Dependencies
The file depends only on Linux integer/endian typedefs being available in the including context. It explicitly documents that RFC1002 packet fields are big-endian, unlike most SMB/CIFS wire fields.

## Integration Points
The structures integrate with the CIFS socket transport layer that frames SMB1 and SMB2 messages over TCP port 139/NetBIOS-style sessions. The definitions are not SMB1-specific even though they live under the SMB client tree; they provide transport framing around SMB PDUs.

## Risks
Endian handling is the primary risk. Misinterpreting `length` or `retarget_ip_addr` as little-endian would desynchronize the stream or connect to the wrong endpoint. The packed session request names are fixed-size NetBIOS encoded names, so callers must provide correctly encoded and padded values.

## Test/Build Signals
Build coverage comes from transport code that includes the header. Runtime signals include successful NetBIOS session negotiation, correct keepalive handling, correct rejection of negative response codes, and correct RFC1002 length calculation for SMB payloads crossing the 64 KiB threshold.
