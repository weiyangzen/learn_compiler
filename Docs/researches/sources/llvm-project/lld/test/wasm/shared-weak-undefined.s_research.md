# Research: sources/llvm-project/lld/test/wasm/shared-weak-undefined.s

## Purpose
This assembly LIT test covers undefined weak references in shared WebAssembly linking. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 11 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump, llvm-ar, rm.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `-d`, `-check-prefix=ASM`, `-p`, `-f`.
- Named symbols/functions/data include `call_weak`, `call_weak_libfunc`, `dylink.0`, `weak_func`, `ret32`.
- Relevant source or checked wasm sections include `wasm:CUSTOM`.
- FileCheck prefixes used: `ASM`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`, `llvm-ar`, `rm`.
- Referenced companion inputs: `%p/Inputs/ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -shared -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d %t.wasm | FileCheck %s -check-prefix=ASM`
- `mkdir -p %t.dir`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.ret32.o %p/Inputs/ret32.s`
- `rm -f %t.dir/libret32.a`
- `llvm-ar cru %t.dir/libret32.a %t.ret32.o`
- 3 additional RUN command(s) in the file.
- Assertion prefixes present: `ASM`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.
