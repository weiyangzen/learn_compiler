# Research: sources/linux/arch/x86/crypto/camellia-aesni-avx2-asm_64.S

## Purpose
This file is the AVX2 expansion of the AES-NI Camellia backend, processing 32 blocks in parallel for ECB encryption/decryption and CBC decryption. It extends the 16-way AVX design with YMM-width byteslicing and wider request throughput.

## Important APIs/Data Structures
- Public symbols: `camellia_ecb_enc_32way`, `camellia_ecb_dec_32way`, `camellia_cbc_dec_32way`.
- Internal engines: `__camellia_enc_blk32`, `__camellia_dec_blk32`.
- Uses the external Camellia context layout through `key_table` and `key_length`.
- Important helpers include `enc_rounds32`, `dec_rounds32`, `fls32`, `inpack32_pre/post`, and `outunpack32`.

## Control Flow
- ECB wrappers clear upper vector state with `vzeroupper`, pack 32 blocks, invoke the internal 32-way engine, then write output in the reordered register sequence required by the byteslice format.
- The internal encrypt engine performs three mandatory round groups and conditionally a fourth group for 192-/256-bit keys.
- Decrypt reverses the same structure and branches on the precomputed maximum key schedule offset.
- CBC decrypt reserves stack scratch space up front, uses the destination buffer as temporary storage only when `dst != src`, and then XORs decrypted blocks with the preceding ciphertext stream.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, and `asm/frame.h`.
- Depends on the Camellia key schedule produced by C code and on AVX2-safe FPU context management in the caller.

## Integration Points
- Invoked by `camellia_aesni_avx2_glue.c`.
- Falls back in the glue layer to the 16-way AVX implementation, then 2-way and scalar Camellia helpers for smaller tails.
- Shares the context contract declared in `camellia.h`.

## Risks
- The internal state permutation and the CBC XOR alignment are both easy to break if wrapper load/store ordering changes.
- In-place CBC decryption relies on the explicit `dst == src` detection path.
- The file uses `vzeroupper` explicitly; removing or misplacing it can create calling-convention performance issues when mixing AVX and SSE code.

## Test/Build Signals
- The file exports exactly the three symbols consumed by the AVX2 glue layer.
- Key-length branches and FL/FLINV staging mirror the scalar Camellia schedule, giving a useful cross-check against the non-vector implementation.
- Successful assembly/link requires consistent `struct camellia_ctx` offsets across C and assembly.
