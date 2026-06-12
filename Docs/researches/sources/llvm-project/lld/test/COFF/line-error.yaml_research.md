# Research: sources/llvm-project/lld/test/COFF/line-error.yaml

## Purpose
Validates that YAML/object diagnostics include useful source line or file context when malformed COFF input is rejected.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/subsystem:console`.
- COFF/PE sections or records referenced include `.obj`, `.yaml`, `.tmp`, `.cpp`, `function`, `.debug$S`, `caller1`, `caller22`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- At least one path intentionally expects link failure, so the diagnostic text is part of the asserted behavior.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `not`, `cat`.

## Integration Points
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.

## Risks
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.
- Negative diagnostics must remain precise enough for FileCheck while avoiding wording churn that obscures the underlying validation contract.

## Test and Build Signals
- The file contains 2 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 4 FileCheck expectation line(s); representative checks include `CHECK: lld-link: error: undefined symbol: function`; `CHECK-NEXT: >>> referenced by {{.*}}line-error.yaml.tmp.obj:(caller1)`; `CHECK-NEXT: >>> referenced by E:\file.cpp:1935`.
