# Research: sources/llvm-project/lld/test/wasm/shared.s

## Purpose
This assembly LIT test covers core WebAssembly shared-library output, GOT imports, dylink metadata, and data relocation stubs. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--unresolved-symbols=import-dynamic`, `-shared`, `--disassemble-symbols=__wasm_call_ctors`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefixes`.
- Named symbols/functions/data include `foo`, `data`, `indirect_func`, `indirect_func_external`, `data_addr`, `data_addr_external`, `extern_struct_internal_ptr`, `get_data_address`, `get_func_address`, `get_local_func_address`, `dylink.0`, `__wasm_call_ctors` and more.
- Relevant source or checked wasm sections include `.data.data`, `.data.indirect_func_external`, `.data.indirect_func`, `.data.data_addr`, `.data.data_addr_external`, `.data.extern_struct_internal_ptr`, `.text`, `.custom_section.target_features`, `wasm:CUSTOM`, `wasm:TYPE`, `wasm:IMPORT`, `wasm:FUNCREF` and more.
- Relocation/addressing modifiers visible include `@MBREL`, `@GOT`, `@TBREL`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld --unresolved-symbols=import-dynamic -shared -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump --disassemble-symbols=__wasm_call_ctors,__wasm_apply_data_relocs --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --check-prefixes DIS`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`.
