# Research: sources/llvm-project/lld/test/wasm/why-extract.s

## Purpose
This assembly LIT test covers --why-extract diagnostics for archive member selection. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 20 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, llvm-ar, not, rm, split-file.
- Linker/test options exercised include `-rf`, `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--why-extract=why1`, `--input-file=why1`, `--check-prefix=CHECK1`, `--match-full-lines`, `--strict-whitespace`, `--why-extract=why2`, `--input-file=why2`, `--check-prefix=CHECK2` and additional flags.
- Named symbols/functions/data include `_start`, `a`, `_Z1bv`.
- FileCheck prefixes used: `CHECK1`, `CHECK1-NOT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-NEXT`, `CHECK4`, `CHECK4-NEXT`, `ENTRY`, `ERR`, `MANGLED`, `SCRIPT`, `UNDEFINED`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `llvm-ar`, `not`, `rm`, `split-file`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `rm -rf %t && split-file %s %t`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/main.s -o %t/main.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/a.s -o %t/a.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/a_b.s -o %t/a_b.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %t/b.s -o %t/b.o`
- `llvm-ar rc %t/a.a %t/a.o`
- `llvm-ar rc %t/a_b.a %t/a_b.o`
- `llvm-ar rc %t/b.a %t/b.o`
- 12 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK1`, `CHECK1-NOT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-NEXT`, `CHECK4`, `CHECK4-NEXT`, `ENTRY`, `ERR`, `MANGLED`, `SCRIPT` plus more.
