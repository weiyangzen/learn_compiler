# Research: sources/llvm-project/lld/test/ELF/riscv-relax-wrap.s

## Purpose
validates RISC-V relaxation when symbols or branches wrap address ranges. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-mattr=+relax`, `-r`, `-Ttext=0x10000`, `--wrap=foo`, `-d`, `--no-show-raw-insn`.
- Assembler-defined or checked symbol data includes: `_start`, `foo`, `__wrap_foo`, `call_foo`.
- Assembler directives used as data structures: `.globl`, `.globl`, `.globl`, `.globl`, `.globl`.
- FileCheck prefixes encode expected output contracts: `CHECK2`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK2-LABEL`, `CHECK2-NEXT`, `CHECK2-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax a.s -o a.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax b.s -o b.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax w.s -o w.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax w2.s -o w2.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax call_foo.s -o call_foo.o
ld.lld -r b.o w.o -o bw.o
ld.lld -Ttext=0x10000 a.o bw.o --wrap=foo -o 1
llvm-objdump -d --no-show-raw-insn 1 | FileCheck %s
ld.lld -r a.o b.o -o ab.o
```
Additional `RUN:` lines not repeated here: 4.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`
- Lit command count: `14`.
- Check prefixes/signals: `CHECK2`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK2-LABEL`, `CHECK2-NEXT`, `CHECK2-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `_start`, `foo`, `__wrap_foo`, `call_foo`.
