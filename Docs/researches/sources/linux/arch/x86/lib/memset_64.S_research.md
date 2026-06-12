# Research: sources/linux/arch/x86/lib/memset_64.S

## Purpose
Implements the 64-bit x86 `memset` backend, with a fast-string path for FSRS-capable CPUs and a manual unrolled fallback for others.

## Important APIs/Data Structures
- Exports `__memset` and `memset`, with local fallback `memset_orig`.
- Uses `ALTERNATIVE` on `X86_FEATURE_FSRS`.

## Control Flow
- Fast path copies the destination to `%r9`, broadcasts the byte value through `%al`, executes `rep stosb`, and returns the original destination.
- Fallback expands the byte into a 64-bit repeated pattern, aligns the destination if necessary, writes 64-byte blocks, then 8-byte chunks, then 1-byte tails.
- Unaligned starts larger than 7 bytes are normalized by a single unaligned 8-byte store.

## Dependencies
- Includes export/linkage/cfi support and cpufeature/alternative headers.
- Runs from `.noinstr.text`.

## Integration Points
- Canonical 64-bit x86 out-of-line `memset` used when compiler builtins fall back to library calls.
- Part of the architecture string-helper cluster alongside `memcpy` and `memmove`.

## Risks
- Performance-sensitive alignment and block-size choices are architecture-tuned and easy to disturb.
- Correct return-value preservation depends on the separate saved destination register.

## Test/Build Signals
- Exported symbol and pervasive use provide runtime coverage.
- Alternative patching correctness on FSRS-capable hardware is a key architecture-specific signal.
