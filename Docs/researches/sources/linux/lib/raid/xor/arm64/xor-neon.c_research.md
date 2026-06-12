# Research: sources/linux/lib/raid/xor/arm64/xor-neon.c

## Purpose

Implements ARM64 NEON XOR inner loops and an SHA3 `eor3`-accelerated variant.

## Important APIs and Data Structures

- Defines `__xor_neon_{2,3,4,5}` over `uint64x2_t` vectors.
- Defines `eor3()` inline assembly and eor3 inner helpers, exported through `__DO_XOR_BLOCKS`.

## Control Flow

- The plain NEON helpers process 64 bytes per iteration using four vector loads from destination and each source, XOR, and store.
- The `eor3` helpers combine three operands in one instruction for source-count cases where it reduces XOR chains.

## Dependencies

- Depends on `<asm/neon-intrinsics.h>`, `linux/cache.h`, `xor_impl.h`, and `xor-neon.h`.
- Called only through glue wrappers that manage `scoped_ksimd()`.

## Integration Points

- Provides the compute kernels for `xor_block_neon` and `xor_block_eor3`.
- Integrates with ARM64 CPU feature selection in `xor_arch.h`.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Vector loads assume the core alignment/length contract; partial trailing bytes are not handled here.
- Inline `.arch_extension sha3` must remain isolated to the gated `eor3` template.

## Test and Build Signals

- Build signal is compiling ARM64 NEON intrinsics and SHA3 inline assembly.
- Runtime signal is KUnit parity success on NEON systems and no illegal-instruction faults on non-SHA3 systems.
