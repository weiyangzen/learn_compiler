# Research: sources/linux/drivers/crypto/nx/nx-aes-ccm.c

## Purpose
Implements NX-backed AES-CCM and RFC4309 AES-CCM AEAD operations, including construction of CCM formatting blocks and split handling of associated data versus payload encryption/decryption.

## Important APIs/Data Structures
- `ccm_aes_nx_set_key()` and `ccm4309_aes_nx_set_key()`: configure AES-128 keys, plus RFC4309 nonce extraction.
- `ccm_aes_nx_setauthsize()` / `ccm4309_aes_nx_setauthsize()`: enforce allowed tag sizes.
- `generate_b0()` and `generate_pat()`: construct CCM B0/B1/authentication state for hardware consumption.
- `ccm_nx_encrypt()` / `ccm_nx_decrypt()`: main payload processing loops.
- `struct aead_alg nx_ccm_aes_alg` and `nx_ccm4309_aes_alg`: registrations.

## Control Flow
- `setkey` initializes two CPBs: the main CCM operation CPB and a secondary AEAD CPB used when associated data is large enough to require separate CCA processing.
- `generate_pat()` first formats B0/B1 based on IV, auth size, payload length, and AAD length. Small AAD can be embedded directly; larger AAD is hashed incrementally using the secondary operation descriptor.
- Encryption/decryption then loop over payload chunks through `nx_build_sg_lists()` and `nx_hcall_sync()`, carrying forward returned counter/authentication state (`out_ctr`, `out_pat_or_mac`, `out_s0`) between iterations.
- Decrypt compares the returned MAC against the input trailer and returns `-EBADMSG` on mismatch.

## Dependencies
- NX context/scatterlist helpers from `nx.c`.
- AEAD crypto helpers, scatterwalk copying, and RFC4309/CCM format rules.
- Hardware layout from `nx_csbcpb.h`.

## Integration Points
- Registered by `nx.c` as `ccm(aes)` and `rfc4309(ccm(aes))`.
- Uses the additional AEAD CPB page allocated by `nx_crypto_ctx_init()` for `NX_MODE_AES_CCM`.

## Risks
- Only AES-128 is accepted, despite the broader key-size support elsewhere in NX AES modes.
- CCM formatting is subtle; errors in AAD length encoding or B0/B1 generation would break interoperability rather than failing obviously.
- Decrypt authenticates after processing the ciphertext, so misuse still performs hardware work before returning `-EBADMSG`.

## Test/Build Signals
- Built into `nx-crypto.o` and registered only if OF properties mark `NX_MODE_AES_CCM` usable.
- Validation signal is successful AEAD registration plus encrypt/decrypt/tag verification behavior, especially RFC4309 nonce handling and variable auth sizes.
