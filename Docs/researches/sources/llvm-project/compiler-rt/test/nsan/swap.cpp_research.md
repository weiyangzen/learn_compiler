# Research: sources/llvm-project/compiler-rt/test/nsan/swap.cpp

## Purpose
This file is a NumericalStabilitySanitizer swap tracking regression. It exercises swap-like data movement so native values and shadow values remain paired after memory exchanges. Source comments note: This verifies that shadow memory is tracked correcty across typed and bitcasted swaps.

## Important APIs/data structures
includes `<cassert>`, `<cstddef>`, `<cstdint>`, `<utility>`; defines or references key symbols `__nsan_dump_shadow_mem`, `main`.
High-signal call sites or macros include `__nsan_dump_shadow_mem`, `d7`, `SwapFT`, `std::swap`, `SwapBitcasted`, `assert`, `swap`, `main`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clangxx_nsan`, `%clangxx`, `%clang`, `FileCheck`, `%run`, `<cassert>`, `<cstddef>`, `<cstdint>`, `<utility>`.

## Integration points
Integrates with the NSan lit substitutions (`%clangxx_nsan`, `%run`) and sanitizer runtime diagnostics, usually asserting warning text with FileCheck or a clean process exit for stable algorithms.

## Risks
diagnostic or output wording changes can make checks brittle.

## Test/build signals
4 RUN command(s). Representative RUN command: `%clangxx_nsan -O2 %s -o %t` Additional RUN lines cover 3 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `0x{{[a-f0-9]*}}:    d0 d1 d2 d3 d4 d5 d6 d7   (1.0{{.*}}`; `0x{{[a-f0-9]*}}:    d0 d1 d2 d3 d4 d5 d6 d7   (2.0{{.*}}`; `0x{{[a-f0-9]*}}:    d0 d1 d2 d3 d4 d5 d6 d7   (2.0{{.*}}`.
