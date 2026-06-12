# Research: sources/llvm-project/lld/test/ELF/riscv64-reloc-64-pic.s

## Purpose
validates ELF relocation handling, especially R_RISCV_64, R_RISCV_RELATIVE. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-shared`, `-r`.
- Relocation records named in the test: `R_RISCV_64`, `R_RISCV_RELATIVE`.
- ELF sections inspected or constructed: `.rela.dyn`, `.data`.
- Assembler-defined or checked symbol data includes: `a`, `b`.
- Assembler directives used as data structures: `.globl`, `.hidden`, `.quad`, `.quad`.
- FileCheck prefixes encode expected output contracts: `NM`, `RELOC`, `RELOC-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
ld.lld -shared %t.o -o %t.so
llvm-nm %t.so | FileCheck --check-prefix=NM %s
llvm-readobj -r %t.so | FileCheck --check-prefix=RELOC %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-nm`, `FileCheck`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-nm`, `FileCheck`
- Lit command count: `4`.
- Check prefixes/signals: `NM`, `RELOC`, `RELOC-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_64`, `R_RISCV_RELATIVE`.
- sections: `.rela.dyn`, `.data`.
- symbols/labels: `a`, `b`.
