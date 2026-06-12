# Research: sources/linux/lib/crypto/s390/chacha-s390.S

## Purpose
This s390 assembly file implements the vector-extension ChaCha20 encryption backend used by the s390 architecture wrapper. It provides high-throughput XOR of ChaCha20 keystream with input data using VX vector registers and a fixed 20-round ChaCha core.

## Important APIs/Data Structures
The exported callable symbol is `chacha20_vx(u8 *out, const u8 *inp, size_t len, const u32 *key, const u32 *counter)`. The internal `chacha20_vx_4x` handles shorter vectorized paths. The local `sigma` data block stores ChaCha constants, lane increment vectors, byte-swap permutation masks, and replicated sigma words.

## Control Flow
`chacha20_vx` dispatches to `chacha20_vx_4x` for lengths up to 256 bytes. The main path processes six ChaCha blocks per outer iteration, runs ten double rounds, adds the original state, byte-permutes to output order, XORs with input, and stores output. Tail handling writes one generated block to stack and XORs the remaining bytes one by one.

## Dependencies
It depends on Linux linkage macros, s390 branch thunk support, and s390 FPU/vector instruction macros. Callers must already have enabled and saved the kernel vector/FPU context.

## Integration Points
The declaration is in `s390/chacha-s390.h`, and `s390/chacha.h` calls this routine from `chacha_crypt_arch()` when VX is available, the request is larger than one block, and `nrounds == 20`.

## Risks
The routine assumes the exact s390 calling convention and live vector register behavior. Counter update is done by the C wrapper, so any mismatch between processed block count and wrapper accounting would corrupt stream position. Tail code is byte-oriented and sensitive to stack frame layout.

## Test/Build Signals
Build coverage requires s390 assembly support and the crypto library ChaCha configuration that includes this object. Correctness should be signaled by generic ChaCha/XChaCha crypto tests running on s390 with VX enabled and disabled fallback comparison.
