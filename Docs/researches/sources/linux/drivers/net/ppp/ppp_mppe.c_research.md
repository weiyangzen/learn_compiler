# Research: sources/linux/drivers/net/ppp/ppp_mppe.c

## Purpose
This file implements MPPE support as a PPP CCP compressor backend. Although exposed through the PPP compressor ABI, it encrypts and decrypts PPP frames using MPPE key derivation and ARC4, supports 40-bit and 128-bit modes, handles stateful/stateless coherency counts, and rejects operation in FIPS mode.

## Important APIs/Data Structures
- `struct ppp_mppe_state` stores ARC4 context, SHA1 digest, master/session keys, key length, MPPE control bits, coherency count, stateful/discard state, sanity-error counter, PPP unit/debug values, and stats.
- `get_new_key_from_sha()` and `mppe_rekey()` implement MPPE key derivation using SHA1 pads and ARC4 session-key update.
- `mppe_alloc()` validates options, rejects FIPS mode, and copies master/session keys from the CCP option data.
- `mppe_compress()` encrypts a PPP frame, emits a `PPP_COMP` frame with MPPE overhead, manages coherency count, and rekeys when required.
- `mppe_decompress()` validates MPPE control bits, handles stateful/stateless packet loss and rekey logic, decrypts data, and reconstructs compressed protocol fields.
- `ppp_mppe` is the registered compressor entry for `CI_MPPE` and sets `comp_extra = MPPE_PAD`.

## Control Flow
Module init returns `-ENODEV` in FIPS mode; otherwise it registers the MPPE compressor. PPP negotiation calls `mppe_alloc()` with CCP options containing key material, and CCP ConfAck processing initializes transmit or receive state with `mppe_comp_init()` or `mppe_decomp_init()`.

On transmit, `mppe_compress()` accepts only encryptable PPP protocol values, verifies output space, writes the PPP compressed header and MPPE coherency count, rekeys for stateless mode, flag packets, or pending reset flush, encrypts from the PPP protocol field onward, updates stats, and returns the enlarged frame length. `mppe_comp_reset()` marks that the next transmit packet must flush/rekey after a reset request.

On receive, `mppe_decompress()` validates packet size, output room, encrypted/flush bits, coherency count ordering, and stateful discard recovery. It rekeys as required, decrypts the first byte to determine protocol-field compression, decrypts the remaining payload, updates stats, and returns recoverable or fatal decompression errors based on sanity-error accumulation.

## Dependencies
- Crypto library ARC4 and SHA1 helpers selected by `CONFIG_PPP_MPPE`.
- PPP compressor ABI and registration functions from `ppp_generic.c`.
- MPPE option macros from `ppp_mppe.h`.
- `fips_enabled` blocks insecure ARC4-based MPPE operation.

## Integration Points
- `ppp_generic.c` autoloads this backend through alias `ppp-compress-<CI_MPPE>` and treats negative compressor return values as packet drops when encryption is required.
- The generic decompression path allocates one extra byte for MPPE receive frames because MPPE may need protocol-field reconstruction.
- pppd supplies MPPE CCP options and appended key material to `PPPIOCSCOMPRESS`.

## Risks
- ARC4-based MPPE is disabled in FIPS mode; deployments expecting MPPE must handle module registration failure.
- Key material is stored in kernel state and freed with `kfree_sensitive()`, but debug logging can print keys when debug is enabled.
- Stateful mode packet loss requires discard-state recovery; incorrect coherency handling can produce repeated `DECOMP_ERROR` or fatal teardown.
- MPPE is not compression: every frame grows, and output-space calculations are security-sensitive because unencrypted fallback must be avoided.
- Unsupported MPPC and 56-bit options are represented in the header macros but not implemented by this file.

## Test/Build Signals
- Build requires `CONFIG_PPP_MPPE`, ARC4, SHA1, and PPP compressor exports.
- Runtime registration should fail cleanly under FIPS and otherwise log MPPE compressor registration.
- Tests should cover 40-bit and 128-bit options, stateful and stateless modes, reset-triggered rekeying, late or missing packets, missing encrypted/flush bits, insufficient output buffer, encrypted protocol-field compression, and sensitive-state cleanup.
