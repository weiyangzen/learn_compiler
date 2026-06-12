# Research: sources/llvm-project/lld/test/ELF/riscv-relax-call.s

## Purpose
validates RISC-V call and call relaxation relocation handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=+relax`, `-shared`, `-soname=b.so`, `-T`, `-td`, `--no-show-raw-insn`, `-M`, `-triple=riscv64`, `-mattr=+c,+relax` and 1 more.
- Relocation records named in the test: `R_RISCV_CALL`, `R_RISCV_CALL_PLT`.
- ELF sections inspected or constructed: `.text`, `.plt`.
- Assembler-defined or checked symbol data includes: `_start`, `_start_end`, `bar`, `a`.
- Assembler directives used as data structures: `.global`, `.balign`, `.size`, `.section`, `.section`, `.section`, `.globl`.
- FileCheck prefixes encode expected output contracts: `NORVC`, `RVC`, `RVC32`, `RVC64`, `NORELAX`, `NORELAX-LABEL`, `NORELAX-NEXT`, `NORELAX-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv32 -mattr=+relax a.s -o a.32.o
llvm-mc -filetype=obj -triple=riscv32 -mattr=+relax b.s -o b.32.o
ld.lld -shared -soname=b.so b.32.o -o b.32.so
ld.lld -T lds a.32.o b.32.so -o 32
llvm-objdump -td --no-show-raw-insn -M no-aliases 32 | FileCheck %s --check-prefix=NORVC
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax a.s -o a.64.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax b.s -o b.64.o
ld.lld -shared -soname=b.so b.64.o -o b.64.so
ld.lld -T lds a.64.o b.64.so -o 64
```
Additional `RUN:` lines not repeated here: 13.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`
- Lit command count: `23`.
- Check prefixes/signals: `NORVC`, `RVC`, `RVC32`, `RVC64`, `NORELAX`, `NORELAX-LABEL`, `NORELAX-NEXT`, `NORELAX-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_CALL`, `R_RISCV_CALL_PLT`.
- sections: `.text`, `.plt`.
- symbols/labels: `_start`, `_start_end`, `bar`, `a`.
