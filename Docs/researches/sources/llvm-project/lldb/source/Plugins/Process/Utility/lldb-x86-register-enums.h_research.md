# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-x86-register-enums.h

## Purpose
This header defines LLDB internal register numbers for i386, standard x86_64, and x86_64 platforms that expose `fs_base`/`gs_base`. It is the numbering backbone for x86 register info tables and shared register-set summaries.

## Important APIs/data structures
Within `lldb_private`, the first enum covers i386 GPRs, aliases, FPR/ST/MM/XMM, AVX YMM, MPX, debug registers, and count constants. The second enum covers standard x86_64 GPRs, aliases, FPR/ST/MM/XMM, AVX, MPX, debug registers, and counts. Namespace `x86_64_with_base` defines a third x86_64 numbering with `fs_base` and `gs_base` inserted before `ds`/`es`.

## Control flow
There is no runtime flow. Sequential enum values encode table order, alias groups, and first/last boundaries.

## Dependencies
The header is self-contained. It is included by standard and with-base x86 register info headers and shared helper implementations.

## Integration points
`RegisterInfos_x86_64.h`, `RegisterInfos_x86_64_with_base.h`, and `RegisterInfos_x86_64_with_base_shared.cpp` use these constants for `RegisterInfo` LLDB numbers, alias invalidation arrays, count summaries, and debug-register ranges.

## Risks
Any enum reordering requires coordinated updates across multiple macro-generated tables and shared arrays. The with-base namespace is intentionally distinct from standard x86_64; mixing the two numbering schemes will corrupt register lookup. MPX remains represented even on hardware or OS configurations that may not support it.

## Test/build signals
Builds catch many missing-name errors. Runtime tests should verify i386/x86_64 register listing, alias invalidation, `fs_base`/`gs_base` numbering, AVX/MPX/debug ranges, and consistency with `GetRegInfoShared`.
