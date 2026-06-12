# Research: sources/linux/fs/nfsd/xdr4cb.h

## Purpose
`xdr4cb.h` defines fixed XDR word-count estimates for NFSv4 callback requests and responses. Callback code uses these constants to size RPC buffers for callback compound headers, sequence operations, recalls, layout recalls, notify-lock, offload, recall-any, and callback GETATTR.

## Important APIs/Data Structures
- Base sizing macros include `NFS4_MAXTAGLEN`, `cb_compound_enc_hdr_sz`, `cb_compound_dec_hdr_sz`, `sessionid_sz`, `op_enc_sz`, `op_dec_sz`, `enc_nfs4_fh_sz`, and `enc_stateid_sz`.
- `cb_sequence_enc_sz` and `cb_sequence_dec_sz` account for NFSv4.1 callback sequence payloads and referring call lists.
- Operation-specific macros include `NFS4_enc_cb_recall_sz`, `NFS4_dec_cb_recall_sz`, `NFS4_enc_cb_layout_sz`, `NFS4_dec_cb_layout_sz`, `NFS4_enc_cb_notify_lock_sz`, `NFS4_dec_cb_notify_lock_sz`, `NFS4_enc_cb_offload_sz`, `NFS4_dec_cb_offload_sz`, `NFS4_enc_cb_recall_any_sz`, `NFS4_dec_cb_recall_any_sz`, `NFS4_enc_cb_getattr_sz`, and `NFS4_dec_cb_getattr_sz`.
- Helper component sizes such as `enc_referring_call4_sz`, `enc_referring_call_list4_sz`, and `enc_cb_offload_info_sz` make the larger estimates readable.

## Control Flow
Callback RPC setup selects an operation-specific encoded request size and expected decoded response size. The constants are additive: callback compound header plus optional sequence plus operation body plus per-operation decode status. The file has no functions; its control effect is through compile-time buffer sizing.

## Dependencies
This header relies on NFSv4 constants defined elsewhere, including `NFS4_MAX_SESSIONID_LEN`, `NFS4_FHSIZE`, `NFS4_STATEID_SIZE`, `NFS4_OPAQUE_LIMIT`, `NFS4_VERIFIER_SIZE`, and `NFS4_DEVICEID4_SIZE`-style XDR sizing conventions. It also depends on `XDR_QUADLEN` and standard NFSv4 callback operation layouts.

## Integration Points
- NFSv4 callback implementation includes these sizes when creating callback RPC messages.
- `xdr4.h` supplies many callback-related data structures that correspond to these XDR sizes.
- Tracepoints in `trace.h` observe callback lifecycle and completion events whose RPC buffers are sized with these estimates.

## Risks
- Undercounting a size can cause callback encode/decode buffer exhaustion; overcounting wastes buffer space but is usually safer.
- Protocol evolution or field changes in callback encoders must update these constants in lockstep.
- The macros are word counts, not byte counts, so callers must apply the same unit assumptions consistently.

## Test/Build Signals
- Build coverage comes from compiling NFSv4 callback support.
- Runtime signals include successful callback recall, layout recall, notify-lock, offload completion, recall-any, and callback GETATTR against NFSv4.1+ clients.
- Buffer-size regressions typically show up as callback encode/decode failures or `nfserr_resource`-like paths in callback handling.
