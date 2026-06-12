# Research: sources/llvm-project/lld/test/wasm/section-symbol-relocs.yaml

## Purpose
This YAML fixture covers relocations that target section symbols in YAML-defined wasm objects. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck, llc.
- Linker/test options exercised include `-o`, `-filetype=obj`, `--no-entry`, `-r`, `-check-prefix=RELOC`.
- Named symbols/functions/data include `green`, `red`, `linking`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:CUSTOM`, `wasm:R_WASM_SECTION_OFFSET_I32`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `RELOC`, `RELOC-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `yaml2obj`, `FileCheck`, `llc`.
- Referenced companion inputs: `%S/Inputs/custom.ll`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `yaml2obj %s -o %t.o`
- `llc -filetype=obj  %S/Inputs/custom.ll -o %t2.o`
- `wasm-ld --no-entry -o - %t2.o %t.o | obj2yaml | FileCheck %s`
- `wasm-ld -r --no-entry -o - %t2.o %t.o | obj2yaml | FileCheck %s -check-prefix=RELOC`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `RELOC`, `RELOC-NEXT`.
