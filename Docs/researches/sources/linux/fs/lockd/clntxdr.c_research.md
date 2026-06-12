# Research: sources/linux/fs/lockd/clntxdr.c

## Purpose
This file provides client-side XDR encoding and decoding for NLM versions 1 and 3. It implements the non-v4 wire format using NFSv2-sized file handles and 32-bit lock offsets while registering the base `nlm_program`.

## Important APIs/Data Structures
The primary exported object is `const struct rpc_program nlm_program`. Internal procedure metadata includes `nlm_procedures[]`, version tables for NLMv1 and NLMv3, and optional linkage to `nlm_version4`. Helpers encode/decode cookies, netobjs, NLM status, holders, caller names, and `nlm_lock` objects.

## Control Flow
Call encoders serialize TEST, LOCK, CANCEL, UNLOCK, result, and test-result arguments into an XDR stream. Reply decoders validate cookies and status enums, and decode denied-holder data for TEST replies. `nlm_compute_offsets()` clamps `file_lock` ranges to signed 32-bit NLM offsets and represents EOF locks as zero length. The `PROC()` macro binds each NLM procedure number to encoder, decoder, buffer sizes, stats index, and name.

## Dependencies
The file depends on SUNRPC client XDR/stat APIs, `lockd.h`, NLM constants, NFSv2 file handle sizing from `<uapi/linux/nfs2.h>`, and VFS file-lock range representation.

## Integration Points
`host.c` creates RPC clients that use `nlm_program`. `clntproc.c` prepares `nlm_args` consumed by the encoders and reads `nlm_res` filled by decoders. When `CONFIG_LOCKD_V4` is enabled, the program version array also exposes `nlm_version4` from `clnt4xdr.c`.

## Risks
NLMv1/v3 offset conversion truncates to the protocol's 32-bit signed range, so very large local locks cannot be represented exactly. Wire-size constants must remain synchronized with the actual encoders. Status values are kept in network byte order for upper layers; accidental byte swapping would break status comparisons. Compatibility handling for empty HPUX cookies is intentional.

## Test/Build Signals
Build signals include successful lockd builds with and without `CONFIG_LOCKD_V4`. Runtime signals include NLMv1/v3 RPC success, expected `F_GETLK` holder decoding, correct EOF and clamped range behavior, and RPC statistics for all registered procedure numbers.
