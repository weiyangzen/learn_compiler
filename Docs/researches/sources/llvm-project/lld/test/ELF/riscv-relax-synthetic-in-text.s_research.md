# Research: sources/llvm-project/lld/test/ELF/riscv-relax-synthetic-in-text.s

## Purpose
validates ELF section behavior for .got, .text, .data. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `--filetype=obj`, `-triple=riscv64`, `-mattr=+relax`, `-T`, `-s`.
- ELF sections inspected or constructed: `.got`, `.text`, `.data`.
- Assembler-defined or checked symbol data includes: `_start`, `sym`.
- Assembler directives used as data structures: `.global`, `.word`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t
llvm-mc --filetype=obj -triple=riscv64 -mattr=+relax %t/a.s -o %t/a.o
ld.lld -T %t/a.ld %t/a.o -o %t/a.out
llvm-objdump -s %t/a.out | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`
- Lit command count: `4`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.got`, `.text`, `.data`.
- symbols/labels: `_start`, `sym`.
