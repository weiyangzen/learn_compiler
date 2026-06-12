# Research: sources/llvm-project/lld/test/COFF/mixed-resource-obj.yaml

## Purpose
Validates linking a normal COFF object together with a resource object, preserving the resource tree while producing executable code.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-lldmingw`, `-out:`, `-entry:main`, `-coff-resources`, `-check-prefix=CHECK-RESOURCES`, `-no-print-imm-hex`, `-d`, `-check-prefix=CHECK-DISASM`.
- COFF/PE sections or records referenced include `.o`, `.exe`, `.res`, `.rsrc`, `main`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK-RESOURCES`, `CHECK-RESOURCES-NEXT`, `CHECK-DISASM`, `CHECK-DISASM-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `not`, `cat`.
- External test inputs referenced from this file include `%p/Inputs/id.res.o`.

## Integration Points
- Integrates normal COFF object linking with Windows resource object merging.

## Risks
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 4 RUN directive(s); the first directive is `yaml2obj %s -o %t.o`.
- The file contains 5 FileCheck expectation line(s); representative checks include `CHECK-RESOURCES: Resources [`; `CHECK-RESOURCES-NEXT: Total Number of Resources: 2`; `CHECK-DISASM: <.text>:`.
- The test declares lit requirements: `# REQUIRES: x86`.
