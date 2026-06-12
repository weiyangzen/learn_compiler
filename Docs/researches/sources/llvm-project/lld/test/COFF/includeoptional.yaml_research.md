# Research: sources/llvm-project/lld/test/COFF/includeoptional.yaml

## Purpose
Tests `/include` and `/includeoptional` behavior with archive extraction, LTO symbols, export auto-selection, and undefined optional references.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-f`, `/out:`, `/entry:main`, `/includeoptional:bar`, `/includeoptional:actuallymissing`, `/verbose`.
- COFF/PE sections or records referenced include `.main`, `.obj`, `.yaml`, `.lib`, `.exe`, `.log`, `.tmp`, `main`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `opt`, `rm`, `cat`.
- External test inputs referenced from this file include `%p/Inputs/include1c.yaml`.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 6 RUN directive(s); the first directive is `yaml2obj %s -o %t.main.obj`.
- The file contains 3 FileCheck expectation line(s); representative checks include `CHECK: includeoptional.yaml.tmp.main.obj`; `CHECK: includeoptional.yaml.tmp.lib.lib`; `CHECK: includeoptional.yaml.tmp.lib.lib(includeoptional.yaml.tmp.lib.obj) for bar`.
