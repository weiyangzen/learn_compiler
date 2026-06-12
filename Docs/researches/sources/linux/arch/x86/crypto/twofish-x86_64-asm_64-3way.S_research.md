# Research: sources/linux/arch/x86/crypto/twofish-x86_64-asm_64-3way.S

## Purpose
This file provides the x86_64 3-way parallel Twofish implementation, a middle ground between scalar and AVX paths that processes three blocks at once using general-purpose 64-bit registers.

## Important APIs and Data Structures
- Exported symbols: `__twofish_enc_blk_3way` and `twofish_dec_blk_3way`.
- The encrypt worker accepts a boolean `xor` flag to optionally XOR output.
- Macros such as `encrypt_cycle3`, `decrypt_cycle3`, `inpack_enc3`, and `outunpack_dec3` manage three packed blocks.

## Control Flow
- `__twofish_enc_blk_3way` saves callee-saved registers, packs three blocks, runs eight encrypt cycles, then either stores raw output or XORed output depending on the boolean flag.
- `twofish_dec_blk_3way` packs three ciphertext blocks, runs decrypt cycles in reverse order, and stores the unpacked results.
- This file intentionally stops at three-block parallelism; outer mode walkers decide when to invoke it.

## Dependencies
- x86_64 kernel assembler environment.
- Shared Twofish context layout and tables.
- Caller-managed FPU policy is unnecessary here because it uses integer registers.

## Integration Points
- Wrapped by `twofish_glue_3way.c` and also reused by `twofish_avx_glue.c` for 3-block leftovers after AVX bulk processing.
- Declared in `twofish.h`.

## Risks
- Performance is CPU-dependent; some Intel Atom and Pentium 4 variants are blacklisted at the glue layer because this approach can be slower than scalar code.
- The optional XOR mode requires header and caller agreement on semantics.

## Test/Build Signals
- Build requires the symbols to link into both 3-way and AVX wrappers.
- Tests should cover exact 3-block batches, XOR-enabled encrypt helpers, and scalar equivalence.
