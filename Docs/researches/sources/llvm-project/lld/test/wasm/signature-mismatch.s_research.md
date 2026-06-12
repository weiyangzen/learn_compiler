# Research: sources/llvm-project/lld/test/wasm/signature-mismatch.s

## Purpose
This assembly LIT test covers function signature mismatch warnings, fatal warnings, archive extraction, and synthetic thunk naming. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 12 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-ar, not, rm.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--export=call_ret32`, `--export=ret32`, `-check-prefix=WARN`, `-check-prefix=YAML`, `-r`, `-check-prefix=RELOC`, `-f`, `-check-prefix=ARCHIVE`, `--fatal-warnings` and additional flags.
- Named symbols/functions/data include `_start`, `ret32_address_main`, `ret32`, `call_ret32`, `name`, `__stack_pointer`, `.data`, `linking`, `__indirect_function_table`, `ret32_address`.
- Relevant source or checked wasm sections include `.data`, `wasm:EXPORT`, `wasm:CUSTOM`.
- FileCheck prefixes used: `ARCHIVE`, `ARCHIVE-NEXT`, `ERROR`, `ERROR-NEXT`, `RELOC`, `RELOC-NEXT`, `WARN`, `WARN-NEXT`, `YAML`, `YAML-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-ar`, `not`, `rm`.
- Referenced companion inputs: `%p/Inputs/ret32.s`, `%p/Inputs/call-ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/call-ret32.s -o %t.call.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.main.o`
- `wasm-ld --export=call_ret32 --export=ret32 -o %t.wasm %t.main.o %t.ret32.o %t.call.o 2>&1 | FileCheck %s -check-prefix=WARN`
- `obj2yaml %t.wasm | FileCheck %s -check-prefix=YAML`
- `wasm-ld -r -o %t.reloc.o %t.main.o %t.ret32.o %t.call.o 2>&1 | FileCheck %s -check-prefix=WARN`
- `obj2yaml %t.reloc.o | FileCheck %s -check-prefix=RELOC`
- `rm -f %t.a`
- 4 additional RUN command(s) in the file.
- Assertion prefixes present: `ARCHIVE`, `ARCHIVE-NEXT`, `ERROR`, `ERROR-NEXT`, `RELOC`, `RELOC-NEXT`, `WARN`, `WARN-NEXT`, `YAML`, `YAML-NEXT`.
