# Research: sources/llvm-project/lld/test/ELF/riscv-relax-emit-relocs.s

## Purpose
validates relocation emission after RISC-V relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=+relax`, `-riscv-align-rvc=0`, `-Ttext=0x10000`, `--emit-relocs`, `-dr`, `--no-show-raw-insn`, `-M`, `-triple=riscv64`, `-r` and 1 more.
- Relocation records named in the test: `R_RISCV_JAL`, `R_RISCV_RELAX`, `R_RISCV_ALIGN`, `R_RISCV_CALL_PLT`.
- Assembler-defined or checked symbol data includes: `_start`, `f`.
- Assembler directives used as data structures: `.global`, `.balign`.
- FileCheck prefixes encode expected output contracts: `CHECKR`, `CHECKNORELAX`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECKR-NEXT`, `CHECKR-EMPTY`, `CHECKNORELAX-NEXT`, `CHECKNORELAX-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && mkdir %t && cd %t
llvm-mc -filetype=obj -triple=riscv32 -mattr=+relax %s -o 32.o -riscv-align-rvc=0
ld.lld -Ttext=0x10000 --emit-relocs 32.o -o 32
llvm-objdump -dr --no-show-raw-insn -M no-aliases 32 | FileCheck %s
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax %s -o 64.o -riscv-align-rvc=0
ld.lld -Ttext=0x10000 --emit-relocs 64.o -o 64
llvm-objdump -dr --no-show-raw-insn -M no-aliases 64 | FileCheck %s
ld.lld -r 64.o -o 64.r
llvm-objdump -dr --no-show-raw-insn -M no-aliases 64.r | FileCheck %s --check-prefix=CHECKR
ld.lld --emit-relocs --no-relax 64.o -o 64.norelax
```
Additional `RUN:` lines not repeated here: 1.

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

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `mkdir`
- Lit command count: `11`.
- Check prefixes/signals: `CHECKR`, `CHECKNORELAX`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECKR-NEXT`, `CHECKR-EMPTY`, `CHECKNORELAX-NEXT`, `CHECKNORELAX-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_JAL`, `R_RISCV_RELAX`, `R_RISCV_ALIGN`, `R_RISCV_CALL_PLT`.
- symbols/labels: `_start`, `f`.
