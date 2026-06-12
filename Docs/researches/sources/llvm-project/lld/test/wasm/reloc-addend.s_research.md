# Research: sources/llvm-project/lld/test/wasm/reloc-addend.s

## Purpose
This assembly LIT test covers relocation addend preservation and encoding in WebAssembly object/link output. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-r`, `--disassemble-symbols=_start`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefixes`.
- Named symbols/functions/data include `foo`, `bar`, `_start`, `negative_addend`.
- Relevant source or checked wasm sections include `.bss.foo`, `.data.bar`, `.data.negative_addend`, `.text`, `wasm:CODE`, `wasm:R_WASM_MEMORY_ADDR_LEB`, `wasm:DATA`, `wasm:R_WASM_MEMORY_ADDR_I32`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -r -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump --disassemble-symbols=_start --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --check-prefixes DIS`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`.
