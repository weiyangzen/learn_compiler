# Research: sources/linux/arch/x86/crypto/twofish_glue_3way.c

## Purpose
This module registers the 3-way parallel Twofish skcipher implementation and applies CPU-based blacklisting where the 3-way strategy is known to underperform.

## Important APIs and Data Structures
- Exported symbols: `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, `twofish_dec_blk_cbc_3way`.
- `struct skcipher_alg tf_skciphers[]` registers ECB/CBC variants at priority 300.
- `is_blacklisted_cpu()` inspects `boot_cpu_data` for specific Intel Atom families and Pentium 4.
- Module parameter `force` bypasses the blacklist.

## Control Flow
- ECB paths use 3-block batches first and scalar fallback for the tail.
- CBC encrypt is scalar; CBC decrypt uses `twofish_dec_blk_cbc_3way()` for 3-block groups and scalar cleanup for leftovers.
- `twofish_3way_init()` refuses registration on blacklisted CPUs unless `force` is set, otherwise it registers the skciphers.

## Dependencies
- `twofish.h` for scalar and 3-way helper declarations.
- Shared ECB/CBC walker macros.
- `boot_cpu_data` CPU-family information from the x86 core.

## Integration Points
- Driver names are `ecb-twofish-3way` and `cbc-twofish-3way`.
- Supplies helper symbols later reused by `twofish_avx_glue.c`.
- Occupies the priority tier between the raw scalar driver and the AVX wrapper.

## Risks
- Performance heuristics are hard-coded to specific vendors/families and can age poorly.
- The 3-way CBC helper must preserve source ciphertext when decrypting in place.
- The `force` module parameter can enable a configuration known to be slower, which complicates performance expectations.

## Test/Build Signals
- Build should verify exported helper symbols and parameter metadata.
- Runtime tests should cover blacklist behavior, `force=1` override, and 3-block/tail boundary cases.
