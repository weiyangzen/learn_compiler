# Research: sources/linux/arch/x86/lib/checksum_32.S

## Purpose
Implements 32-bit x86 software checksum primitives for networking, including pure checksum accumulation and checksum-plus-copy with user-access fault handling.

## Important APIs/Data Structures
- Exports `csum_partial` and `csum_partial_copy_generic`.
- Supports two implementations of `csum_partial`: a generic path and a Pentium Pro/II tuned path gated by `CONFIG_X86_USE_PPRO_CHECKSUM`.
- The `EXC(...)` macro attaches exception fixups to load/store instructions in the copy-and-checksum path.

## Control Flow
- `csum_partial` aligns the source, accumulates large unrolled chunks, folds carry, and finishes odd tails with byte/word handling; odd-start buffers are rotated appropriately.
- `csum_partial_copy_generic` performs the same checksum accumulation while copying from source to destination, using exception-table fixups to redirect faults and zero `%eax` state as required by the fixup type.
- The PPro-tuned variants rely on large unrolled blocks and computed jumps for throughput.

## Dependencies
- Includes export/linkage support plus `asm/asm.h`, `asm/errno.h`, and `asm/nospec-branch.h`.
- Depends on x86 exception-table conventions and the networking checksum ABI.

## Integration Points
- Used by higher-level checksum wrappers and networking code on 32-bit x86.
- Selected from `arch/x86/lib/Makefile` when 32-bit checksum support is needed.

## Risks
- Handwritten assembly mixes carry propagation, alignment handling, and exception fixups; small changes can silently corrupt checksums.
- Fault-aware copy logic must preserve both checksum semantics and destination-state expectations on partial copies.
- CPU-specific tuned paths increase maintenance burden across microarchitectures.

## Test/Build Signals
- Built on 32-bit x86 via `checksum_32.o`.
- Exported symbols and exception-table assembly must link cleanly; runtime validation comes from networking checksum correctness and usercopy fault tests.
