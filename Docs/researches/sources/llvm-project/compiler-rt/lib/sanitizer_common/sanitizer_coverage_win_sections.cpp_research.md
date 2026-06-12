# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_coverage_win_sections.cpp

## Purpose
This Windows-only source defines linker section delimiters for sanitizer coverage guard, counter, and pc-table arrays.

## Important APIs/data structures
It defines `__start___sancov_cntrs`, `__stop___sancov_cntrs`, `__start___sancov_guards`, `__stop___sancov_guards`, `__start___sancov_pcs`, and `__stop___sancov_pcs` in ordered COFF sections. It uses `.SCOV$CA/.SCOV$CZ`, `.SCOV$GA/.SCOV$GZ`, and `.SCOVP$A/.SCOVP$Z`.

## Control flow
There is no executable flow. The linker sorts section suffixes alphabetically so start symbols precede compiler-emitted middle data and stop symbols follow it. Linker comments merge writable coverage data into `.data` and pc tables into `.rdata`.

## Dependencies
The file is guarded by `SANITIZER_WINDOWS`, includes `sanitizer_platform.h` and `<stdint.h>`, and depends on MSVC `#pragma section`, `__declspec(allocate)`, and `#pragma comment(linker, ...)`.

## Integration points
Coverage runtime code uses these delimiter symbols to discover compiler-emitted coverage arrays on Windows, emulating ELF start/stop section symbols.

## Risks
Alignment and padding are subtle; the file uses `uint8_t` stop markers with `align(1)` to avoid count mismatches. Linker behavior changes could alter section ordering or merging. The start symbol address points before the middle data by design.

## Test/build signals
Signals include MSVC/Windows sanitizer coverage builds, tests that guard/counter/pc-table ranges have matching sizes, and link map or runtime checks that sections merge as expected.
