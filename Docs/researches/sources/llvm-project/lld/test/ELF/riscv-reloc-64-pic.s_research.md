# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-64-pic.s

## Purpose
validates ELF relocation handling, especially R_RISCV_32. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-shared`.
- Relocation records named in the test: `R_RISCV_32`.
- ELF sections inspected or constructed: `.data`.
- Assembler-defined or checked symbol data includes: `a`.
- Assembler directives used as data structures: `.globl`, `.long`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
not ld.lld -shared %t.o -o /dev/null 2>&1 | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- covers target triples: `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- Lit command count: `2`.
- Check prefixes/signals: `CHECK`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- relocations: `R_RISCV_32`.
- sections: `.data`.
- symbols/labels: `a`.
