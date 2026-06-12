# Research: sources/llvm-project/lld/test/ELF/riscv-relocatable-align.s

## Purpose
validates relocatable links preserving RISC-V alignment relocations. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-mattr=+c,+relax`, `-mattr=+c`, `-r`, `-dr`, `-M`, `-triple=riscv32`, `-mattr=+relax`, `-Ttext=0x10000`, `--crel`.
- Relocation records named in the test: `R_RISCV_CALL_PLT`, `R_RISCV_RELAX`, `R_RISCV_ALIGN`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `foo`, `b0`, `c0`, `d0`, `e0`.
- Assembler directives used as data structures: `.globl`, `.section`, `.globl`, `.option`, `.option`, `.balign`, `.option`, `.reloc`, `.balign`, `.balign`, `.reloc`, `.word`.
- FileCheck prefixes encode expected output contracts: `CHECK-REL`, `CHECK1`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK1-NEXT`, `CHECK1-EMPTY`, `CHECK2`, `CHECK2-NEXT`, `CHECK2-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax a.s -o ac.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax b.s -o bc.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax b1.s -o b1c.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax c.s -o cc.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c d.s -o dc.o
ld.lld -r bc.o dc.o -o bd.ro
ld.lld -r bc.o bc.o ac.o bc.o b1c.o cc.o dc.o -o out.ro
llvm-objdump -dr -M no-aliases out.ro | FileCheck %s
llvm-readelf -r out.ro | FileCheck %s --check-prefix=CHECK-REL
```
Additional `RUN:` lines not repeated here: 12.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv64`, `riscv32`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`, `riscv32`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`, `rm`
- Lit command count: `22`.
- Check prefixes/signals: `CHECK-REL`, `CHECK1`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK1-NEXT`, `CHECK1-EMPTY`, `CHECK2`, `CHECK2-NEXT`, `CHECK2-EMPTY`, `CHECK3-REL`, `CHECK3-REL-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_CALL_PLT`, `R_RISCV_RELAX`, `R_RISCV_ALIGN`.
- sections: `.text`.
- symbols/labels: `_start`, `foo`, `b0`, `c0`, `d0`, `e0`.
