# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-rvc.s

## Purpose
validates compressed RISC-V relocation processing. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=+c`, `-Ttext=0x10000`, `--defsym`, `-d`, `-M`, `--no-show-raw-insn`.
- Relocation records named in the test: `R_RISCV_RVC_BRANCH`, `R_RISCV_RVC_JUMP`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.option`, `.global`, `.reloc`, `.reloc`, `.reloc`, `.reloc`.
- FileCheck prefixes encode expected output contracts: `CHECK-LABEL`, `CHECK-NEXT`, `RANGE`, `ALIGN`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && mkdir %t && cd %t
llvm-mc -filetype=obj -triple=riscv32 -mattr=+c %s -o a.o
ld.lld -Ttext=0x10000 a.o --defsym ba=_start-32 --defsym bb=_start+32 \
  --defsym ja=_start-124 --defsym jb=_start+132
llvm-objdump -d -M no-aliases --no-show-raw-insn a.out | FileCheck %s
not ld.lld -Ttext=0x10000 a.o --defsym ba=_start+0x100 --defsym bb=_start \
  --defsym ja=_start+0x804 --defsym jb=_start+6 2>&1 \
  | FileCheck --check-prefix=RANGE %s --implicit-check-not=error:
not ld.lld -Ttext=0x10000 a.o --defsym ba=_start+5 --defsym bb=_start \
  --defsym ja=_start+5 --defsym jb=_start+6 2>&1 \
```
Additional `RUN:` lines not repeated here: 1.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `mkdir`.
- target triples/features visible in commands: `riscv32`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `mkdir`
- Lit command count: `11`.
- Check prefixes/signals: `CHECK-LABEL`, `CHECK-NEXT`, `RANGE`, `ALIGN`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_RVC_BRANCH`, `R_RISCV_RVC_JUMP`.
- sections: `.text`.
- symbols/labels: `_start`.
