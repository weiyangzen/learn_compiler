# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_coverage_win_sections.cpp

## Purpose
This file defines Windows section delimiters for SanitizerCoverage arrays. It recreates the ELF-style start/stop symbol pattern using MSVC section-sorting rules so the runtime can discover guard, counter, and PC-table ranges at link time.

## Important APIs/Data Structures
The file declares `__start___sancov_cntrs`, `__stop___sancov_cntrs`, `__start___sancov_guards`, `__stop___sancov_guards`, `__start___sancov_pcs`, and `__stop___sancov_pcs`, and places them into specially named `.SCOV$*` and `.SCOVP$*` sections with `#pragma section` and `__declspec(allocate(...))`.

## Control Flow
There is no runtime logic. The important flow happens in the linker: subsection names ending in `A`, `M`, and `Z` sort the sentinels before and after the real middle data, while `#pragma comment(linker, "/MERGE:...")` folds those sections into `.data` or `.rdata`.

## Dependencies
It depends on `SANITIZER_WINDOWS`, the MSVC section-allocation extension syntax, and PE/COFF linker behavior described in the file comments.

## Integration Points
The Windows SanitizerCoverage runtime uses these start/stop markers to compute the bounds of compiler-emitted arrays without requiring ELF linker scripts or start/stop symbol conventions.

## Risks
The implementation is intentionally linker-specific and relies on careful type choices to suppress unwanted padding. The comments call out a concrete mismatch risk between 1-byte counters and 8-byte PC entries if the linker aligns end markers unexpectedly.

## Test/Build Signals
This file is Windows-only and its success criterion is link layout, not runtime behavior. If the linker honors the section ordering and merge directives, the runtime will see contiguous counter/guard/pc ranges.
