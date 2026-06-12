# Research: sources/llvm-project/lld/test/COFF/includeoptional2.yaml

## Purpose
Tests `/include` and `/includeoptional` behavior with archive extraction, LTO symbols, export auto-selection, and undefined optional references.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/entry:main`, `/includeoptional:undeffunc`, `/verbose`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `undeffunc`, `main`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `opt`, `not`, `cat`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: error: undefined symbol: undeffunc`.
