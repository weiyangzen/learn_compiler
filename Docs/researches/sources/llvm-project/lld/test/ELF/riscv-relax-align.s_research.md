# Research: sources/llvm-project/lld/test/ELF/riscv-relax-align.s

## Purpose
validates RISC-V linker relaxation around alignment padding. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=+relax`, `-Ttext=0x10000`, `-td`, `--no-show-raw-insn`, `-M`, `--no-relax`, `-triple=riscv64`, `-riscv-align-rvc=0`, `--gc-sections` and 2 more.
- Relocation records named in the test: `R_RISCV_ALIGN`, `R_RISCV_HI20`, `R_RISCV_RELAX`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `a`, `b`, `c`, `d`, `e`, `f`, `.L1`, `.L2`.
- Assembler directives used as data structures: `.global`, `.balign`, `.balign`, `.size`, `.size`, `.size`, `.size`, `.section`, `.balign`, `.size`, `.size`, `.size`.
- FileCheck prefixes encode expected output contracts: `GC`, `CHECKR`, `CHECK-DAG`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECKR-NEXT`, `CHECKR-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && mkdir %t && cd %t
llvm-mc -filetype=obj -triple=riscv32 -mattr=+relax %s -o 32.o
ld.lld -Ttext=0x10000 32.o -o 32
llvm-objdump -td --no-show-raw-insn -M no-aliases 32 | FileCheck %s
ld.lld -Ttext=0x10000 --no-relax 32.o -o 32.norelax
llvm-objdump -td --no-show-raw-insn -M no-aliases 32.norelax | FileCheck %s
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax %s -riscv-align-rvc=0 -o 64.o
ld.lld -Ttext=0x10000 64.o -o 64
llvm-objdump -td --no-show-raw-insn -M no-aliases 64 | FileCheck %s
ld.lld -Ttext=0x10000 --no-relax 64.o -o 64.norelax
```
Additional `RUN:` lines not repeated here: 5.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `mkdir`.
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
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `mkdir`
- Lit command count: `15`.
- Check prefixes/signals: `GC`, `CHECKR`, `CHECK-DAG`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECKR-NEXT`, `CHECKR-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_ALIGN`, `R_RISCV_HI20`, `R_RISCV_RELAX`.
- sections: `.text`.
- symbols/labels: `_start`, `a`, `b`, `c`, `d`, `e`, `f`, `.L1`, `.L2`.
