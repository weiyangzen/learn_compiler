# Research: sources/llvm-project/compiler-rt/test/nsan/stable_sort.cpp

## Purpose
This file is a NumericalStabilitySanitizer memory-shadow regression. It checks that STL sorting and element moves preserve shadow values for mixed integer/double pairs. Source comments note: Check compilation mode that is required to call memcpy/memmove.

## Important APIs/data structures
includes `<algorithm>`, `<cstddef>`, `<cstdio>`, `<utility>`, `<vector>`; defines or references key symbols `__nsan_dump_shadow_mem`, `main`.
High-signal call sites or macros include `__nsan_dump_shadow_mem`, `d7`, `push_back`, `Run`, `types`, `size`, `reserve`, `emplace_back`, `std::stable_sort`, `begin`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clangxx_nsan`, `%clangxx`, `%clang`, `FileCheck`, `%run`, `<algorithm>`, `<cstddef>`, `<cstdio>`, `<utility>`, `<vector>`.

## Integration points
Integrates with the NSan lit substitutions (`%clangxx_nsan`, `%run`) and sanitizer runtime diagnostics, usually asserting warning text with FileCheck or a clean process exit for stable algorithms.

## Risks
diagnostic or output wording changes can make checks brittle.

## Test/build signals
4 RUN command(s). Representative RUN command: `%clangxx_nsan -O2 -g %s -o %t` Additional RUN lines cover 3 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `{{.*}}: d0 d1 d2 d3 d4 d5 d6 d7 (1.02800000000000002487)`; `{{.*}}: d0 d1 d2 d3 d4 d5 d6 d7 (7.95099999999999962341)`; `{{.*}}: d0 d1 d2 d3 d4 d5 d6 d7 (7.95099999999999962341)`.
