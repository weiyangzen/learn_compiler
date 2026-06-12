# Research: sources/llvm-project/lld/test/ELF/riscv-tlsdesc.s

## Purpose
validates TLS descriptor relocations and relaxations. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-shared`, `-soname=c.64.so`, `-triple=riscv32`, `--defsym`, `-soname=c.32.so`, `-z`, `-r`, `-x`, `--no-show-raw-insn` and 9 more.
- Relocation records named in the test: `R_RISCV_TLSDESC`, `R_RISCV_TLS_TPREL64`.
- ELF sections inspected or constructed: `.got`, `.rela.dyn`, `.rel.dyn`, `.tbss`.
- Assembler-defined or checked symbol data includes: `a`, `c`, `.Ltlsdesc_hi0`, `.Ltlsdesc_hi1`, `.Ltlsdesc_hi2`, `b`.
- Assembler directives used as data structures: `.section`, `.globl`, `.zero`, `.zero`, `.zero`, `.globl`.
- FileCheck prefixes encode expected output contracts: `GD64-RELA`, `GD64`, `GD64-REL`, `NOREL`, `LE64`, `IE64-RELA`, `IE64`, `GD32-REL`, `IE32`, `IE64A`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 a.s -o a.64.o
llvm-mc -filetype=obj -triple=riscv64 c.s -o c.64.o
ld.lld -shared -soname=c.64.so c.64.o -o c.64.so
llvm-mc -filetype=obj -triple=riscv32 --defsym ELF32=1 a.s -o a.32.o
llvm-mc -filetype=obj -triple=riscv32 --defsym ELF32=1 c.s -o c.32.o
ld.lld -shared -soname=c.32.so c.32.o -o c.32.so
ld.lld -shared -z now a.64.o c.64.o -o a.64.so
llvm-readobj -r -x .got a.64.so | FileCheck --check-prefix=GD64-RELA %s
llvm-objdump --no-show-raw-insn -M no-aliases -h -d a.64.so | FileCheck %s --check-prefix=GD64
```
Additional `RUN:` lines not repeated here: 19.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `rm`.
- target triples/features visible in commands: `riscv64`, `riscv32`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`, `riscv32`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- TLS model tests can regress silently if relaxation changes preserve symbols but alter dynamic relocations, GOT entries, or descriptor call sequences.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `rm`
- Lit command count: `29`.
- Check prefixes/signals: `GD64-RELA`, `GD64`, `GD64-REL`, `NOREL`, `LE64`, `IE64-RELA`, `IE64`, `GD32-REL`, `IE32`, `IE64A`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_TLSDESC`, `R_RISCV_TLS_TPREL64`.
- sections: `.got`, `.rela.dyn`, `.rel.dyn`, `.tbss`.
- symbols/labels: `a`, `c`, `.Ltlsdesc_hi0`, `.Ltlsdesc_hi1`, `.Ltlsdesc_hi2`, `b`.
