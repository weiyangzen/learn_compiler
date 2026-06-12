# Research: sources/llvm-project/lld/test/COFF/export-limit.s

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-triple`, `-filetype=obj`, `-o`, `-dll`, `-noentry`, `-out:`, `-def:`.
- Named symbols under test include `f`.
- COFF/PE sections or records referenced include `.py`, `.obj`, `.dll`.
- The source uses assembly-level COFF directives such as `.globl`, `.def`, `.section`, relocatable data, and machine triples to construct focused object files.

## Control Flow
- The lit flow begins with setup commands declared in the RUN lines, then feeds the generated artifacts to lld-link or LLVM inspection tools.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-mc`, `FileCheck`, `env`, `not`.
- Target triples include `x86_64-win32`.
- External test inputs referenced from this file include `%p/Inputs/def-many.py`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 5 RUN directive(s); the first directive is `%python %p/Inputs/def-many.py 65535 > %t-65535.def`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: error: too many exported symbols (got 65536, max 65535)`.
- The test declares lit requirements: `# REQUIRES: x86`.
