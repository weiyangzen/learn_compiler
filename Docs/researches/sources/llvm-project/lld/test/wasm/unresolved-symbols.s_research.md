# Research: sources/llvm-project/lld/test/wasm/unresolved-symbols.s

## Purpose
This assembly LIT test covers unresolved symbol policy modes: report, warn, ignore, and dynamic import. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 21 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-readobj, not, split-file.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--no-gc-sections`, `-check-prefix=ERRUND`, `--unresolved-symbols=report-all`, `--unresolved-symbols=xxx`, `-check-prefix=ERR1`, `--unresolved-symbols`, `--unresolved-symbols=ignore-all`, `-check-prefix=IGNORE`, `--warn-unresolved-symbols` and additional flags.
- Named symbols/functions/data include `_start`, `get_data_addr`, `get_func_addr`, `foo`, `name`, `undefined`, `undef_func`.
- Relevant source or checked wasm sections include `wasm:IMPORT`, `wasm:ELEM`, `wasm:CODE`, `wasm:CUSTOM`, `wasm:FUNCTION`.
- FileCheck prefixes used: `ERR1`, `ERRNOPIC`, `ERRUND`, `IGNORE`, `IGNORE-NEXT`, `IGNORE-NOT`, `IMPORT`, `IMPORT-NEXT`, `IMPORTUNDEFINED`, `IMPORTUNDEFINED-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-readobj`, `not`, `split-file`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `split-file %s %t`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/main.s -o %t/main.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/secondary.s -o %t/secondary.o`
- `not wasm-ld --no-gc-sections %t/main.o %t/secondary.o -o /dev/null 2>&1 | \`
- `FileCheck -check-prefix=ERRUND %s`
- `not wasm-ld --no-gc-sections %t/main.o %t/secondary.o -o /dev/null --unresolved-symbols=report-all 2>&1 | \`
- `FileCheck -check-prefix=ERRUND %s`
- `not wasm-ld %t/main.o -o /dev/null --unresolved-symbols=xxx 2>&1 | \`
- 13 additional RUN command(s) in the file.
- Assertion prefixes present: `ERR1`, `ERRNOPIC`, `ERRUND`, `IGNORE`, `IGNORE-NEXT`, `IGNORE-NOT`, `IMPORT`, `IMPORT-NEXT`, `IMPORTUNDEFINED`, `IMPORTUNDEFINED-NOT`.
