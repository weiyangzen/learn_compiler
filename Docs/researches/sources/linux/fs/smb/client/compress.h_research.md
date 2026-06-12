# Research: sources/linux/fs/smb/client/compress.h

## Purpose

`compress.h` declares the CIFS client interface for SMB 3.1.1 compression support. It exposes request-compression and eligibility helpers when `CONFIG_CIFS_COMPRESSION` is enabled and provides inert stubs when compression is disabled.

The header also defines SMB compression header length constants and the minimum payload size used by write compression policy.

## Important APIs and Data Structures

- `SMB_COMPRESS_HDR_LEN` is the compression transform header size excluding `OriginalPayloadSize`, expressed as 16 bytes.
- `SMB_COMPRESS_PAYLOAD_HDR_LEN` is the compression payload header size excluding `OriginalPayloadSize`, expressed as 8 bytes.
- `SMB_COMPRESS_MIN_LEN` is `PAGE_SIZE`, the minimum write length considered for compression.
- `typedef int (*compress_send_fn)(struct TCP_Server_Info *, int, struct smb_rqst *)` abstracts the SMB send path used by `smb_compress()`.
- `int smb_compress(struct TCP_Server_Info *server, struct smb_rqst *rq, compress_send_fn send_fn)` sends a compressed form of an eligible write request or falls back to the original request where appropriate.
- `bool should_compress(const struct cifs_tcon *tcon, const struct smb_rqst *rq)` decides whether a read/write request is eligible for SMB compression.
- `smb_compress_alg_valid(__le16 alg, bool valid_none)` validates negotiated/specified compression algorithms. In this implementation, `SMB3_COMPRESS_LZ77` and `SMB3_COMPRESS_PATTERN` are supported; `SMB3_COMPRESS_NONE` is valid only when the caller explicitly allows it through `valid_none`.

## Control Flow

Under `CONFIG_CIFS_COMPRESSION`, consumers include this header and call `should_compress()` before choosing a compressed send path. If true for a write request, the caller can pass the request to `smb_compress()` along with its normal transport send function. Algorithm validation is inline and can be used during negotiation or response parsing without a function call.

When compression is not configured, `smb_compress()` is a stub returning `-EOPNOTSUPP`, `should_compress()` always returns false, and `smb_compress_alg_valid()` returns `-EOPNOTSUPP`. This keeps callers buildable while preventing accidental compression behavior.

## Dependencies

The header includes Linux `uio` and kernel headers plus SMB/CIFS protocol state headers: `../common/smb2pdu.h` and `cifsglob.h`. It depends on SMB3 compression algorithm constants such as `SMB3_COMPRESS_NONE`, `SMB3_COMPRESS_LZ77`, and `SMB3_COMPRESS_PATTERN`, and on client request/session types such as `struct smb_rqst`, `struct TCP_Server_Info`, and `struct cifs_tcon`.

## Integration Points

This header is the narrow public boundary between the SMB2/SMB3 send/negotiation code and the compression implementation in `compress.c` plus algorithm implementations under `compress/`. It lets send paths compile independently of compression configuration and centralizes supported algorithm validation.

Negotiation code can use `smb_compress_alg_valid()` to reject unsupported algorithms, while I/O send code can use `should_compress()` and `smb_compress()` to decide and execute compressed writes.

## Risks

The disabled-config stub for `smb_compress_alg_valid()` returns an integer error code even though the enabled helper semantically returns boolean truth values. Callers must treat the disabled path carefully and not assume all nonzero values mean "algorithm valid"; typical use should be guarded by compression configuration or should compare explicitly.

The supported algorithm list in `smb_compress_alg_valid()` must stay synchronized with actual implementations. This header currently marks LZ77 and PATTERN as supported, but the listed implementation files only include LZ77 in this subset; callers that select PATTERN need a matching implementation elsewhere.

`SMB_COMPRESS_MIN_LEN` ties compression policy to `PAGE_SIZE`. On systems with larger page sizes, the threshold changes automatically, which may affect compression coverage and performance.

## Test and Build Signals

Build tests should cover both `CONFIG_CIFS_COMPRESSION=y` and disabled configurations to verify the real declarations and stubs have compatible call sites. Negotiation tests should verify `SMB3_COMPRESS_NONE` is rejected where protocol negotiation disallows it and accepted only when `valid_none` is true. Send-path tests should verify disabled compression never calls into compression code and reports `-EOPNOTSUPP` if invoked directly.
