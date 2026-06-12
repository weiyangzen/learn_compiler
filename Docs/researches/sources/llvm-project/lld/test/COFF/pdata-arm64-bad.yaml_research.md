# Research: sources/llvm-project/lld/test/COFF/pdata-arm64-bad.yaml

## Purpose
Tests ARM64 `.pdata` unwind-record handling, including valid table layout and rejection of malformed table sizes.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/entry:func1`, `/subsystem:console`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.yaml`, `func3`, `.pdata`, `func2`, `func1`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `env`, `not`, `rm`, `cat`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates with ARM64EC/ARM64X hybrid linking, machine-specific thunks, and architecture-specific unwind/load-config rules.
- Integrates with Windows unwind metadata sorting, validation, and `.pdata`/`.xdata` association rules.

## Risks
- Architecture-specific relocation and unwind encodings create risk that a change valid on x64 breaks ARM64, ARM64EC, or ARM64X output.
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 1 FileCheck expectation line(s); representative checks include `CHECK: unexpected .pdata size: 20 is not a multiple of 8`.
