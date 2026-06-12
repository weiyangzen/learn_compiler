# Research: sources/llvm-project/lld/test/COFF/export-armnt.yaml

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/dll`, `/export:exportfn1`, `/export:exportfn2`, `/export:exportdata`, `-p`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.yaml`, `.tmp`, `.drectve`, `_DllMainCRTStartup`, `exportfn1`, `exportfn2`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.
- The relevant PE structures are the export directory and the import library records emitted for exported symbols.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `llvm-objdump`, `FileCheck`, `rm`, `cat`.

## Integration Points
- Integrates with lld COFF export parsing, export table layout, import-library writer behavior, and symbol decoration logic.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 7 FileCheck expectation line(s); representative checks include `CHECK:      Export Table:`; `CHECK:      DLL name: export-armnt.yaml.tmp.dll`; `CHECK:      Ordinal      RVA  Name`.
- The test declares lit requirements: `# REQUIRES: arm`.
