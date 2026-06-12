# Research: sources/llvm-project/lld/test/wasm/startstop.ll

## Purpose
This LLVM IR test covers __start_/__stop_ section-boundary symbol synthesis. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: wasm-ld, obj2yaml, FileCheck, llvm-objdump, llc.
- Linker/test options exercised include `-filetype=obj`, `-o`, `--export=get_start`, `--export=get_end`, `--export=foo`, `--export=var1`, `-d`, `--no-show-raw-insn`, `--check-prefix=ASM`.
- Named symbols/functions/data include `foo`, `bar`, `__start_mysection`, `__stop_mysection`, `get_start`, `get_end`, `_start`, `entry`.
- Relevant source or checked wasm sections include `wasm:DATA`.
- FileCheck prefixes used: `ASM`, `ASM-EMPTY`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`, `llc`.
- Referenced companion inputs: `%p/Inputs/explicit-section.ll`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llc -filetype=obj -o %t.o %s`
- `llc -filetype=obj %p/Inputs/explicit-section.ll -o %t2.o`
- `wasm-ld --export=get_start --export=get_end --export=foo --export=var1 %t.o %t2.o -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d --no-show-raw-insn %t.wasm | FileCheck %s --check-prefix=ASM`
- Assertion prefixes present: `ASM`, `ASM-EMPTY`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.
