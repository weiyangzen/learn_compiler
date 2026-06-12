# Research: sources/linux/arch/loongarch/include/asm/alternative-asm.h

## Purpose
This header provides assembly-side support macros for LoongArch alternative instruction patching. It lets hand-written assembly embed original instructions and replacement sequences keyed to CPU feature bits.

## Important APIs/Data Structures
Important macros include `old_len`, `new_len1`, `new_len2`, `alt_max_short(a, b)`, and the labeled instruction templates around `140`, `141`, `142`, `143`, `144`, and `145`. These macros generate the metadata and padding needed to describe patchable instruction regions in assembly.

## Control Flow
There is no runtime control flow in the header itself, but it shapes the runtime patching path by defining how alternative instruction sections are encoded into the binary. The macro expansions control source and replacement lengths and ensure padding for safe in-place replacement.

## Dependencies
It depends on `<asm/asm.h>` and on the generic alternative-patching framework understanding the emitted section layout. Feature identifiers used by call sites must align with the runtime CPU capability model.

## Integration Points
This is the assembly counterpart to `alternative.h`, which provides similar facilities for inline assembly in C. Low-level LoongArch assembly code can use these macros to conditionally patch instruction sequences after CPU feature detection.

## Risks
Alternative patching is fragile because replacement size, alignment, and metadata must be exact. A wrong length calculation or malformed section entry can corrupt executable code at runtime.

## Test/Build Signals
Build signals include successful assembly of users of these macros and correct section generation. Runtime validation requires booting on CPUs with different feature sets and confirming patched instructions behave as intended.
