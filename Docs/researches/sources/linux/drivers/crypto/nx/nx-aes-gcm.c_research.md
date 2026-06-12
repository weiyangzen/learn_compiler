# Research: sources/linux/drivers/crypto/nx/nx-aes-gcm.c

## Purpose
Implements NX-backed AES-GCM and RFC4106 AES-GCM AEAD support, including GMAC/AAD-only handling, zero-length message special cases, and iterative payload processing with carried authentication state.

## Important APIs/Data Structures
- `gcm_aes_nx_set_key()` and `gcm4106_aes_nx_set_key()`: configure key size and RFC4106 nonce storage.
- `nx_gca()`: helper for GHASH/authentication processing of associated data.
- `gmac()`: AAD-only authentication path.
- `gcm_empty()`: zero-length payload helper that temporarily switches to ECB mode to derive the tag.
- `gcm_aes_nx_crypt()`: main encrypt/decrypt engine.
- `struct nx_gcm_rctx` and `nx_ctx->priv.gcm`: hold per-request IV and per-transform nonce/auth buffers.

## Control Flow
- `setkey` initializes both the primary GCM CPB and the secondary GCA CPB, selecting the appropriate property slot for 128/192/256-bit AES.
- `gcm_aes_nx_crypt()` sets the counter to 1, handles the special cases `(nbytes == 0 && assoclen == 0)` via `gcm_empty()` and `(nbytes == 0 && assoclen > 0)` via `gmac()`, otherwise:
  - authenticates AAD through `nx_gca()`,
  - loops over payload slices with `nx_build_sg_lists()` and `nx_hcall_sync()`,
  - feeds returned `out_cnt`, `out_pat_or_mac`, and `out_s0` back into the next iteration.
- Encrypt appends the final tag to `req->dst`; decrypt reads the input tag from `req->src` and returns `-EBADMSG` on mismatch.

## Dependencies
- NX core helpers and AEAD extra-CPB allocation from `nx.c`.
- GCM IV/auth size helpers from the crypto layer.
- CPB layouts/mode constants from `nx_csbcpb.h`.

## Integration Points
- Registered by `nx.c` as `gcm(aes)` and `rfc4106(gcm(aes))`.
- Uses `nx_ctx->csbcpb_aead` for the AAD/authentication sub-operation mode `NX_MODE_AES_GCA`.

## Risks
- State carryover across partial calls is subtle; wrong updates to `out_cnt`, `out_pat_or_mac`, or `out_s0` would produce silent authentication failures.
- Decrypt reduces `nbytes` by auth size internally; malformed caller lengths can surface late.
- `gcm_empty()` temporarily repurposes the ECB key region and must restore mode/state correctly.

## Test/Build Signals
- Built into `nx-crypto.o`; runtime registration requires OF property support for `NX_MODE_AES_GCM`.
- Strong verification signals are RFC4106 nonce handling, AAD-only GMAC behavior, zero-length payload tags, and decrypt `-EBADMSG` failure paths.
