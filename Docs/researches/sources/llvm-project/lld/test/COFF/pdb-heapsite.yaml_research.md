# Research: sources/llvm-project/lld/test/COFF/pdb-heapsite.yaml

## Purpose
Exercises PDB debug-info emission for COFF links, including publics, FPO/frame data, global symbol GC, heap allocation sites, imports, and inlinee line records.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `-dll`, `-debug`, `-noentry`, `-nodefaultlib`, `-out:`, `-pdb:`, `-symbols`.
- COFF/PE sections or records referenced include `.obj`, `.exe`, `.pdb`, `.cpp`, `.drectve`, `.debug$S`, `operator`, `__formal`.
- The source uses YAML COFF object modeling (`--- !COFF`) to spell machine headers, sections, symbols, relocations, and raw section data precisely.
- The debug data structures are CodeView/PDB streams such as publics, globals, frame data, inlinee lines, and symbol records.

## Control Flow
- The lit flow starts by materializing the YAML COFF description with `yaml2obj`.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, `CHECK-NEXT`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `yaml2obj`, `FileCheck`, `opt`, `llvm-pdbutil`, `rm`, `cat`.

## Integration Points
- Integrates with CodeView/PDB generation, debug section retention, and debug symbol filtering after GC or import resolution.
- Integrates with Windows unwind metadata sorting, validation, and `.pdata`/`.xdata` association rules.

## Risks
- PDB expectations can drift when CodeView record layout, section indices, GC filtering, or debug path handling changes.
- YAML object tests encode raw COFF details directly; small structural changes can move offsets or diagnostics without changing source-level intent.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `yaml2obj %s -o %t.obj`.
- The file contains 2 FileCheck expectation line(s); representative checks include `CHECK: S_HEAPALLOCSITE [size = 16]`; `CHECK-NEXT:   type = 0x1000 (Foo), addr = {{.*}} call size = 5`.
