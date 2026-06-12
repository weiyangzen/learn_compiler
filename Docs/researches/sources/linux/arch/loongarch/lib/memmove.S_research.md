# Research: sources/linux/arch/loongarch/lib/memmove.S

## Purpose
This file implements `memmove`/`__memmove` plus the reverse-copy helper needed when source and destination overlap.

## Important APIs/Data Structures
Key symbols are `memmove`, `__memmove`, `__rmemcpy`, `__rmemcpy_generic`, and `__rmemcpy_fast`. The entry point exports both `memmove` and `__memmove`.

## Control Flow
`memmove` first compares source and destination: if `dst < src` it delegates to `__memcpy`, if `src < dst` it uses reverse copy via `__rmemcpy`, and if equal it returns immediately. The reverse-copy helper mirrors the `memcpy` structure, selecting a generic bytewise backward copy or a fast block-copy path that works from the end of the range toward the beginning.

## Dependencies
It depends on the `memcpy` implementation for non-overlapping forward copies, on alternative patching for unaligned-capable CPUs, and on the same low-level ABI support as the other memory primitives.

## Integration Points
This is the architecture-standard overlap-safe memory move primitive used by generic kernel code.

## Risks
Correct overlap handling is the entire reason this file exists, so off-by-one mistakes in the reverse path would be particularly serious. The fast reverse path also reuses `__memcpy_small` for short sizes, so assumptions shared with `memcpy.S` must remain valid.

## Test/Build Signals
Successful export/linking is the build signal. Runtime validation requires correct results across overlapping and non-overlapping regions of many sizes and alignments.
