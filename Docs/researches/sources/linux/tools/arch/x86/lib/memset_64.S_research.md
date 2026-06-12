# Research: sources/linux/tools/arch/x86/lib/memset_64.S

## Purpose
`memset_64.S` implements the x86_64 kernel/tool assembly `memset` and `__memset` routines, with an alternative fast-string path for CPUs with FSRS.

## Important APIs/Data Structures
- Exports `__memset` and aliases/export symbols for `memset`.
- Uses `rdi` destination, `rsi` byte value, `rdx` byte count, returning original destination in `rax`.
- `ALTERNATIVE` selects between `memset_orig` and a `rep stosb` implementation based on `X86_FEATURE_FSRS`.
- The fallback expands the byte value to a 64-bit repeated pattern, aligns the destination, writes 64-byte blocks, then handles 8-byte and byte tails.

## Control Flow
The entry path either jumps to `memset_orig` or executes the fast-string sequence. The fallback saves the original destination, builds the repeated byte pattern, performs an unaligned 8-byte store if needed to reach alignment, loops over 64-byte chunks, loops over remaining 8-byte chunks, then writes any final bytes one at a time before returning the saved destination.

## Dependencies
- Includes export, linkage, CFI type, cpufeatures, and alternative patching headers.
- Requires x86_64 assembly and kernel symbol macros.
- Depends on `X86_FEATURE_FSRS` from `cpufeatures.h`.

## Integration Points
- Provides low-level memory fill for x86_64 kernel/tool-linked code.
- Runtime alternatives allow CPUs with fast short repeat stores to use compact `rep stosb`.
- Symbol aliases expose the implementation under standard `memset` names.

## Risks
- Alignment and tail handling must be exact for all lengths, especially 0 to 7 bytes.
- The initial unaligned store path must not write beyond the requested range when count is small.
- Alternative path must preserve ABI return value and clobber expectations.
- Instrumentation is constrained because the code lives in `.noinstr.text`.

## Test/Build Signals
- Assembly build should succeed with the linkage and alternative macros.
- Runtime tests should cover all small lengths, unaligned destinations, all byte values, large buffers, and FSRS/non-FSRS paths where possible.
- Symbol export checks should verify both `__memset` and `memset` aliases resolve.
