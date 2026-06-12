# Research: sources/llvm-project/lld/test/ELF/riscv-tlsdesc-gd-mixed.s

## Purpose
validates TLS descriptor relocations and relaxations. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-shared`, `-r`.
- Relocation records named in the test: `R_RISCV_TLSDESC`, `R_RISCV_TLS_DTPMOD64`, `R_RISCV_TLS_DTPREL64`.
- ELF sections inspected or constructed: `.rela.dyn`, `.tbss`.
- Assembler-defined or checked symbol data includes: `a`, `.Ltlsdesc_hi0`.
- Assembler directives used as data structures: `.section`, `.globl`, `.zero`, `.zero`.
- FileCheck prefixes encode expected output contracts: `RELA`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
ld.lld -shared %t.o -o %t.so
llvm-readobj -r %t.so | FileCheck %s --check-prefix=RELA
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- TLS model tests can regress silently if relaxation changes preserve symbols but alter dynamic relocations, GOT entries, or descriptor call sequences.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `3`.
- Check prefixes/signals: `RELA`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_TLSDESC`, `R_RISCV_TLS_DTPMOD64`, `R_RISCV_TLS_DTPREL64`.
- sections: `.rela.dyn`, `.tbss`.
- symbols/labels: `a`, `.Ltlsdesc_hi0`.
