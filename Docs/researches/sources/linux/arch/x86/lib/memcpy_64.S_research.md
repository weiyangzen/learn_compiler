# Research: sources/linux/arch/x86/lib/memcpy_64.S

## Purpose
Implements the 64-bit x86 `memcpy` backend, choosing between a fast-string path for FSRM-capable CPUs and a handcrafted overlap-aware copy routine for other systems.

## Important APIs/Data Structures
- Exports `__memcpy` and `memcpy`, with local fallback `memcpy_orig`.
- Uses `ALTERNATIVE` on `X86_FEATURE_FSRM`.

## Control Flow
- Fast path saves the destination in `%rax`, copies with `rep movsb`, and returns.
- Fallback inspects size and relative low-byte addresses to choose forward or backward copying, then uses 32-byte unrolled blocks and specialized tails for 16/8/4/1-byte ranges.
- Despite being `memcpy`, the fallback includes backward copy handling to avoid false dependence and overlap-related hazards on some microarchitectures.

## Dependencies
- Includes export/linkage/cfi support and cpufeature/alternative headers.
- Runs from `.noinstr.text`.

## Integration Points
- Canonical 64-bit x86 `memcpy` implementation used when the compiler emits out-of-line copies.
- Related to `memmove_64.S` and `memset_64.S` as part of the x86 string helper set.

## Risks
- Highly tuned size/overlap heuristics can regress either correctness or performance if altered casually.
- Alternative patching means behavior differs by CPU feature set.

## Test/Build Signals
- Exported symbols are heavily exercised across the kernel.
- Runtime validation requires both correctness on overlapping-adjacent cases and performance sanity on FSRM vs non-FSRM hardware.
