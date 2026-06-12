# Research: sources/llvm-project/lld/test/ELF/riscv-pcrel-hilo-error-sections.s

## Purpose
validates RISC-V PC-relative HI20/LO12 pairing, diagnostics, and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_PCREL_LO12`.
- ELF sections inspected or constructed: `.text`, `.data`.
- Assembler-defined or checked symbol data includes: `a`, `.Lpcrel_hi0`, `.Lpcrel_hi1`, `.Lpcrel_hi2`.
- Assembler directives used as data structures: `.section`, `.section`, `.global`, `.word`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NOT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
not ld.lld %t.o 2>&1 | FileCheck %s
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
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- Lit command count: `2`.
- Check prefixes/signals: `CHECK`, `CHECK-NOT`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- relocations: `R_RISCV_PCREL_LO12`.
- sections: `.text`, `.data`.
- symbols/labels: `a`, `.Lpcrel_hi0`, `.Lpcrel_hi1`, `.Lpcrel_hi2`.
