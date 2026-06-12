# Research: sources/llvm-project/lld/test/wasm/reproduce.s

## Purpose
This assembly LIT test covers wasm-ld reproducer archive generation and response-file capture. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 11 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, rm, env, tar.
- Linker/test options exercised include `-rf`, `-p`, `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--reproduce=`, `--check-prefix=TAR`, `--check-prefix=TAR2`, `--check-prefix=RSP`, `--check-prefix=VERSION`.
- Named symbols/functions/data include `_start`.
- FileCheck prefixes used: `RSP`, `TAR`, `TAR2`, `UNSUPPORTED`, `VERSION`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `rm`, `env`, `tar`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `rm -rf %t.dir`
- `mkdir -p %t.dir`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.dir/foo.o %s`
- `wasm-ld --reproduce=%t.dir/repro.tar -o %t.dir/out.wasm %t.dir/foo.o`
- `env LLD_REPRODUCE=%t.dir/repro2.tar wasm-ld -o %t.dir/out.wasm %t.dir/foo.o`
- `cd %t.dir`
- `tar tf repro.tar | FileCheck --check-prefix=TAR %s`
- `tar tf repro2.tar | FileCheck --check-prefix=TAR2 %s`
- 3 additional RUN command(s) in the file.
- Assertion prefixes present: `RSP`, `TAR`, `TAR2`, `UNSUPPORTED`, `VERSION`.
