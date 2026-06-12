# Research: sources/llvm-project/lld/test/wasm/pie.s

## Purpose
This assembly LIT test covers position-independent executable linking, dynamic relocations, and the interaction with extended-const and shared memory start functions. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 10 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-emscripten`, `-o`, `--no-gc-sections`, `-pie`, `--unresolved-symbols=import-dynamic`, `--disassemble-symbols=__wasm_call_ctors`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefixes`, `--extra-features=extended-const`, `--check-prefix=EXTENDED-CONST` and additional flags.
- Named symbols/functions/data include `_start`, `dylink.0`, `name`, `external_func`, `__wasm_call_ctors`, `__wasm_apply_data_relocs`, `__wasm_apply_global_relocs`, `foo`, `get_data_address`, `get_internal_func1_address`, `get_internal_func2_address`, `internal_func1` and more.
- Relevant source or checked wasm sections include `.data`, `.text`, `.custom_section.target_features`, `wasm:CUSTOM`, `wasm:IMPORT`, `wasm:FUNCREF`, `wasm:I32`, `wasm:START`, `wasm:GLOBAL`.
- Relocation/addressing modifiers visible include `@GOT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `DISASSEM`, `DISASSEM-EMPTY`, `DISASSEM-LABEL`, `DISASSEM-NEXT`, `DISASSEM-SHMEM`, `DISASSEM-SHMEM-EMPTY`, `DISASSEM-SHMEM-LABEL`, `DISASSEM-SHMEM-NEXT`, `EXTENDED-CONST`, `EXTENDED-CONST-NEXT`, `EXTENDED-CONST-NOT`, `SHMEM`, `SHMEM-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`.
- Referenced companion inputs: `%S/Inputs/internal_func.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-emscripten -o %t.o %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-emscripten %S/Inputs/internal_func.s -o %t.internal_func.o`
- `wasm-ld --no-gc-sections -pie --unresolved-symbols=import-dynamic -o %t.wasm %t.o %t.internal_func.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump --disassemble-symbols=__wasm_call_ctors,__wasm_apply_data_relocs --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --check-prefixes DISASSEM`
- `wasm-ld --no-gc-sections -pie --unresolved-symbols=import-dynamic --extra-features=extended-const -o %t.extended.wasm %t.o %t.internal_func.o`
- `obj2yaml %t.extended.wasm | FileCheck %s --check-prefix=EXTENDED-CONST`
- `wasm-ld --no-gc-sections --shared-memory -pie --unresolved-symbols=import-dynamic -o %t.shmem.wasm %t.o %t.internal_func.o`
- 2 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `DISASSEM`, `DISASSEM-EMPTY`, `DISASSEM-LABEL`, `DISASSEM-NEXT`, `DISASSEM-SHMEM`, `DISASSEM-SHMEM-EMPTY`, `DISASSEM-SHMEM-LABEL`, `DISASSEM-SHMEM-NEXT`, `EXTENDED-CONST`, `EXTENDED-CONST-NEXT` plus more.
