# Research: sources/linux/arch/x86/lib/copy_page_64.S

## Purpose
Implements fast 4 KiB page copying on 64-bit x86, selecting between `rep movsq` and a register-unrolled fallback depending on CPU features.

## Important APIs/Data Structures
- Exports `copy_page` and contains local fallback `copy_page_regs`.
- Uses `ALTERNATIVE` on `X86_FEATURE_REP_GOOD` to select the string-copy fast path.

## Control Flow
- Fast path loads `%ecx` with `4096/8` and executes `rep movsq`.
- Fallback saves `%rbx` and `%r12`, then copies 64-byte blocks with eight loads and eight stores per iteration, including prefetch in the main loop, and finishes with a small final loop.

## Dependencies
- Includes export/linkage/cfi support plus `asm/cpufeatures.h` and `asm/alternative.h`.
- Assumes fixed page size and standard x86-64 calling convention.

## Integration Points
- Used by low-level memory-management and copy routines that need page-granularity copies.
- Selected into 64-bit builds by the x86 library Makefile.

## Risks
- Highly tuned assembly depends on page size, alignment assumptions, and microarchitectural feature detection.
- Register-saving discipline must stay correct because the fallback clobbers multiple callee-saved registers.

## Test/Build Signals
- Exported symbol and alternative patching must assemble/link correctly.
- Runtime throughput and correctness on CPUs with and without `REP_GOOD` are the practical validation points.
