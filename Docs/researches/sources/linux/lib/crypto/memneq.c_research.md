# Research: sources/linux/lib/crypto/memneq.c

## Purpose

`memneq.c` implements the kernel crypto library's constant-time-ish memory inequality primitive used for comparing authentication tags and secret-derived values.

## Important APIs and Data Structures

- `__crypto_memneq()` compares two buffers and returns nonzero if they differ.
- Size-specialized helpers handle common fixed lengths such as 16 bytes and word-sized chunks.
- The implementation accumulates differences instead of returning on the first mismatch.

## Control Flow

The comparator processes the requested byte range, folding XOR differences into an accumulator across all selected bytes. For selected sizes it uses specialized word loads to reduce overhead; otherwise it falls back to a general byte/word loop. The final accumulator is normalized to an inequality result and exported.

## Dependencies

The file depends on kernel fixed-width integer types, compiler barriers or optimization control used by the implementation, unaligned-safe access assumptions encoded in the helpers, and export infrastructure. Public callers normally reach it through `crypto_memneq()` from `<crypto/utils.h>`.

## Integration Points

AEAD and MAC code, including `chacha20poly1305.c` and `curve25519.c`, use this primitive to avoid early-exit comparisons on tags or all-zero secret checks. It is a low-level utility shared across crypto library users.

## Risks

The function reduces timing leakage from mismatch position but is still subject to compiler and microarchitectural effects. Callers must use the result correctly: nonzero means unequal. Passing invalid pointers or lengths remains undefined kernel behavior. Any rewrite must preserve no-early-exit semantics.

## Test and Build Signals

Build signals include `__crypto_memneq` export resolution. Runtime signals include tests that equal buffers return zero, differing buffers return nonzero for mismatches at every offset, and generated code inspection or side-channel-oriented review showing no data-dependent early return.
