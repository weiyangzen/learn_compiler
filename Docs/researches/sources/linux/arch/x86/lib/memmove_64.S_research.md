# Research: sources/linux/arch/x86/lib/memmove_64.S

## Purpose
Implements 64-bit x86 `memmove`, combining CPU-feature-based string-copy alternatives with explicit forward/backward overlap handling and tuned register-copy tails.

## Important APIs/Data Structures
- Exports `__memmove` and `memmove`.
- Uses `ALTERNATIVE_2` to switch among manual-copy, ERMS `rep movsb`, and FSRM-short-copy behaviors.

## Control Flow
- Saves the destination in `%rax`, determines whether overlap requires backward copying, and branches into forward or backward machinery.
- Large aligned copies may use `rep movsq`/`rep movsb`; smaller or misaligned copies use 32-byte unrolled loops.
- Final tails use dedicated 16/8/4/2/1-byte move sequences.

## Dependencies
- Includes export/linkage/cfi support and cpufeature/alternative headers.
- Lives in `.noinstr.text`.

## Integration Points
- Standard 64-bit x86 out-of-line `memmove`.
- Shares design patterns with `memcpy_64.S` and `memset_64.S`.

## Risks
- Alternative patching and overlap branching create many CPU/path combinations that need correctness coverage.
- Small-tail handling is duplicated logic that can drift from the larger-copy invariants.

## Test/Build Signals
- Exported and widely exercised throughout the kernel.
- Correctness on overlapping source/destination ranges plus alternative-patched performance are the important signals.
