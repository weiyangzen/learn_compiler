# Research: sources/llvm-project/lld/test/ELF/riscv64-reloc-got32-pcrel.s

## Purpose
validates GOT relocation generation and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-shared`, `--noinhibit-exec`, `-S`, `--no-print-imm-hex`, `-s`, `-d`.
- Relocation records named in the test: `R_RISCV_GOT32_PCREL`.
- ELF sections inspected or constructed: `.got`, `.data`.
- Assembler-defined or checked symbol data includes: `bar`, `_start`.
- Assembler directives used as data structures: `.section`, `.globl`, `.globl`, `.word`, `.word`, `.word`, `.word`, `.word`.
- FileCheck prefixes encode expected output contracts: `WARN`, `SEC`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
ld.lld %t.o -o %t.so -shared --noinhibit-exec 2>&1 | FileCheck %s --check-prefix=WARN
llvm-readelf -S %t.so | FileCheck --check-prefix=SEC %s
llvm-objdump --no-print-imm-hex -s -d %t.so | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `4`.
- Check prefixes/signals: `WARN`, `SEC`, `CHECK`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_GOT32_PCREL`.
- sections: `.got`, `.data`.
- symbols/labels: `bar`, `_start`.
