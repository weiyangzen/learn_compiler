# Research: sources/llvm-project/lld/test/wasm/shared-export-dynamic.s

## Purpose
This assembly LIT test covers export selection in shared-linking mode when --export-dynamic is used. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `-check-prefix=DEFAULT`, `--no-export-dynamic`, `-check-prefix=NO-EXPORT`.
- Named symbols/functions/data include `foo`.
- FileCheck prefixes used: `DEFAULT`, `NO-EXPORT-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -shared -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s -check-prefix=DEFAULT`
- `wasm-ld -shared --no-export-dynamic -o %t2.wasm %t.o`
- `obj2yaml %t2.wasm | FileCheck %s -check-prefix=NO-EXPORT`
- Assertion prefixes present: `DEFAULT`, `NO-EXPORT-NOT`.
