# Research: sources/llvm-project/lld/test/ELF/riscv-tlsdesc-relax.s

## Purpose
validates TLS descriptor relocations and relaxations. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `--defsym`, `-mattr=+c,+relax`, `-shared`, `-soname=c.64.so`, `-z`, `--no-show-raw-insn`, `-M`, `-h`, `-d` and 3 more.
- Relocation records named in the test: `R_RISCV_TLSDESC_HI20`, `R_RISCV_RELAX`, `R_RISCV_TLSDESC_LOAD_LO12`, `R_RISCV_TLSDESC_ADD_LO12`, `R_RISCV_TLSDESC_CALL`, `R_RISCV_JAL`.
- ELF sections inspected or constructed: `.got`, `.tbss`.
- Assembler-defined or checked symbol data includes: `_start`, `a`, `b`, `foo`, `.Ltlsdesc_hi0`, `.Ltlsdesc_hi1`, `.Ltlsdesc_hi2`.
- Assembler directives used as data structures: `.globl`, `.balign`, `.option`, `.reloc`, `.option`, `.section`, `.globl`, `.zero`, `.zero`, `.globl`, `.zero`.
- FileCheck prefixes encode expected output contracts: `GD64`, `LE64`, `LE64A`, `IE64`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 --defsym PAD=0 -mattr=+c,+relax a.s -o a.64.o
llvm-mc -filetype=obj -triple=riscv64 --defsym PAD=5000 -mattr=+c,+relax a.s -o aa.64.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax c.s -o c.64.o
ld.lld -shared -soname=c.64.so c.64.o -o c.64.so
ld.lld -shared -z now a.64.o c.64.o -o a.64.so -z separate-code
llvm-objdump --no-show-raw-insn -M no-aliases -h -d a.64.so | FileCheck %s --check-prefix=GD64
ld.lld -e 0 -z now a.64.o c.64.o -o a.64.le -z separate-code --emit-relocs
llvm-objdump --no-show-raw-insn -M no-aliases -hdr a.64.le | FileCheck %s --check-prefix=LE64
ld.lld -e 0 -z now aa.64.o c.64.o -o aa.64.le -z separate-code
```
Additional `RUN:` lines not repeated here: 3.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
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
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`
- Lit command count: `13`.
- Check prefixes/signals: `GD64`, `LE64`, `LE64A`, `IE64`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_TLSDESC_HI20`, `R_RISCV_RELAX`, `R_RISCV_TLSDESC_LOAD_LO12`, `R_RISCV_TLSDESC_ADD_LO12`, `R_RISCV_TLSDESC_CALL`, `R_RISCV_JAL`.
- sections: `.got`, `.tbss`.
- symbols/labels: `_start`, `a`, `b`, `foo`, `.Ltlsdesc_hi0`, `.Ltlsdesc_hi1`, `.Ltlsdesc_hi2`.
