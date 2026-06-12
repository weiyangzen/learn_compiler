# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-copy.s

## Purpose
validates copy relocation generation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-shared`, `-soname=t1.so`, `-r`, `-S`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_COPY`.
- ELF sections inspected or constructed: `.rela.dyn`.
- FileCheck prefixes encode expected output contracts: `REL`, `REL32`, `NM32`, `REL64`, `NM64`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %p/Inputs/relocation-copy.s -o %t1.o
ld.lld -shared %t1.o -soname=t1.so -o %t1.so
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.o
ld.lld %t.o %t1.so -o %t
llvm-readobj -r %t | FileCheck --check-prefixes=REL,REL32 %s
llvm-nm -S %t | FileCheck --check-prefix=NM32 %s
llvm-mc -filetype=obj -triple=riscv64 %p/Inputs/relocation-copy.s -o %t1.o
ld.lld -shared %t1.o -soname=t1.so -o %t1.so
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
ld.lld %t.o %t1.so -o %t
```
Additional `RUN:` lines not repeated here: 2.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-nm`, `FileCheck`.
- target triples/features visible in commands: `riscv32`, `riscv64`.
- auxiliary input paths referenced by commands: `%p/Inputs/relocation-copy.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/relocation-copy.s`.
- covers target triples: `riscv32`, `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-nm`, `FileCheck`
- Lit command count: `12`.
- Check prefixes/signals: `REL`, `REL32`, `NM32`, `REL64`, `NM64`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_COPY`.
- sections: `.rela.dyn`.
