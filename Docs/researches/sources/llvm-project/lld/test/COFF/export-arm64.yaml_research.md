# Research: sources/llvm-project/lld/test/COFF/export-arm64.yaml

## Purpose
Exercises COFF DLL export handling in lld-link, including export table contents, import-library symbols, decorated names, ordinals, architecture-specific export records, and failure limits.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/dll`, `/export:exportfn1`, `/export:exportfn2`, `/implib:`, `-p`, `-r`, `-check-prefix=RELOCS`.
- COFF/PE sections or records referenced include `.obj`, `.dll`, `.lib`, `.yaml`, `.tmp`, `.idata$6`, `.idata$4`, `.idata$5`.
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
- Integrates with import-library reading/writing and PE import directory construction.
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.

## Risks
- Export-name decoration is easy to regress because x86 stdcall/fastcall, C++ mangled names, weak aliases, and data exports use different public-name rules.
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 6 FileCheck expectation line(s); representative checks include `CHECK:      Export Table:`; `CHECK:      DLL name: export-arm64.yaml.tmp.dll`; `CHECK:      Ordinal      RVA  Name`.
- The test declares lit requirements: `# REQUIRES: aarch64`.
