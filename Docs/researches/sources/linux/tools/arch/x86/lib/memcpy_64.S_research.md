# Research: sources/linux/tools/arch/x86/lib/memcpy_64.S

## Purpose
`memcpy_64.S` implements the x86_64 kernel/tool assembly `memcpy` and `__memcpy` routines, with an alternative fast-string path for CPUs with FSRM.

## Important APIs/Data Structures
- Exports `__memcpy` and aliases/export symbols for `memcpy`.
- Uses System V-style register inputs: `rdi` destination, `rsi` source, `rdx` byte count, returning original destination in `rax`.
- `ALTERNATIVE` selects between `memcpy_orig` and a `rep movsb` sequence based on `X86_FEATURE_FSRM`.
- The fallback copies 32-byte blocks forward or backward and handles tails of 16, 8, 4, and 1 to 3 bytes.

## Control Flow
The entry path either jumps to `memcpy_orig` or uses `rep movsb`. The original path saves the destination, chooses small-tail handling for counts below 32, otherwise compares low address bytes to choose forward versus backward copying to reduce false dependency issues. Loops copy 4x8-byte chunks, then tail handlers write overlapping head/tail chunks for small remaining sizes.

## Dependencies
- Includes export, linkage, errno, cpufeatures, and alternative patching headers.
- Requires x86_64 assembly, `.noinstr.text`, and kernel symbol macros.
- Depends on `X86_FEATURE_FSRM` from `cpufeatures.h`.

## Integration Points
- Provides the low-level memory copy routine used by kernel/tool-linked code on x86_64.
- Integrates with runtime alternative patching so CPU features select the optimized implementation.
- Symbol aliases make the implementation available under standard `memcpy` names.

## Risks
- `memcpy` is not required to support overlapping regions; backward path is for performance/false dependency, not a `memmove` guarantee.
- Incorrect tail overlap logic can corrupt small copies.
- Alternative patching must preserve calling convention and return value.
- Being in `.noinstr.text` means instrumentation constraints apply.

## Test/Build Signals
- Assembly build should succeed with the kernel/tool linkage macros.
- Runtime tests should cover sizes 0 through at least 64, unaligned pointers, forward/backward address relationships, and FSRM/non-FSRM paths where possible.
- Symbol export checks should verify both `__memcpy` and `memcpy` aliases resolve.
