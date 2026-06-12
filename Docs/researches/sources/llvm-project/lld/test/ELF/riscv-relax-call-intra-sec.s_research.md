# Research: sources/llvm-project/lld/test/ELF/riscv-relax-call-intra-sec.s

## Purpose
validates RISC-V call and call relaxation relocation handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-mattr=+c,+relax`, `-Ttext=0x10000`, `-d`, `--no-show-raw-insn`, `-M`.
- Relocation records named in the test: `R_RISCV_CALL`.
- Assembler-defined or checked symbol data includes: `_start`, `a`, `b`, `c`.
- Assembler directives used as data structures: `.global`, `.space`, `.space`.
- FileCheck prefixes encode expected output contracts: `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax %s -o %t.o
ld.lld -Ttext=0x10000 %t.o -o %t
llvm-objdump -d --no-show-raw-insn -M no-aliases %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- Lit command count: `3`.
- Check prefixes/signals: `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_CALL`.
- symbols/labels: `_start`, `a`, `b`, `c`.
