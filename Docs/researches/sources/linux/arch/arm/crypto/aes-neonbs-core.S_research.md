# Research: sources/linux/arch/arm/crypto/aes-neonbs-core.S

## Purpose
Implements the bit-sliced NEON AES backend used for high-throughput ECB, CBC decrypt, CTR, and XTS processing on 32-bit ARM without relying on lookup tables.

## Important APIs/data structures
- Exported assembly entry points: `aesbs_convert_key`, `aesbs_ecb_encrypt/decrypt`, `aesbs_cbc_decrypt`, `aesbs_ctr_encrypt`, `aesbs_xts_encrypt/decrypt`.
- Internal vector naming scheme (`q0`-`q15` aliases, `rounds`, `bskey`) and bit-slice transform macros.
- Macros such as `in_bs_ch`, `out_bs_ch`, and inverse forms implement lane rearrangement around the AES rounds.

## Control flow
The file first defines the bit-slice conversion machinery and register conventions, then builds key-conversion and multi-block AES routines around 8-block NEON batches. Public mode entry points are thin wrappers around those batch engines; decryption and XTS paths add tweak or inverse transform handling. The implementation is optimized around processing multiple blocks in parallel, which explains why some single-block cases are left to fallback logic in the glue layer.

## Dependencies
Requires NEON assembly support and the calling convention expected by `aes-neonbs-glue.c`. The comments cite the Kaesper/Schwabe AES-GCM paper and OpenSSL ARM code as the algorithmic basis.

## Integration points
This is the compute backend for `aes-neonbs-glue.c`, which handles key preparation, fallback AES usage for unsupported corner cases, scatterwalk orchestration, and CryptoAPI registration.

## Risks
Bit-sliced code is intrinsically hard to audit; transform mistakes can affect every mode while still appearing superficially plausible. Throughput assumptions are tuned for 8-block batches, so mismatches with glue-side tail handling are a common boundary risk.

## Test/build signals
Successful assembly with NEON support is the build signal. Runtime validation depends on the glue layer registering algorithms and routing only the supported cases into these entry points.
