# Research: sources/llvm-project/lld/test/ELF/riscv-feature-zicfilp-unlabeled.s

## Purpose
validates RISC-V Zicfilp feature property handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `--filetype=obj`, `--triple=riscv32`, `--triple=riscv64`, `--fatal-warnings`, `-n`, `--shared`, `-z`.
- ELF sections inspected or constructed: `.note.gnu.property`, `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `f1`, `f2`, `f3`, `ndesc_begin`, `ndesc_end`.
- Assembler directives used as data structures: `.section`, `.balign`, `.asciz`, `.globl`, `.type`, `.balign`, `.globl`, `.type`, `.globl`, `.type`, `.type`.
- FileCheck prefixes encode expected output contracts: `ZICFILP`, `REPORT-WARN`, `REPORT-ERROR`, `INVALID`, `CONFLICT`, `FORCE-CONFLICT`, `OVERRIDE`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc --filetype=obj --triple=riscv32 rv32-f1-s.s -o rv32-f1-s.o
llvm-mc --filetype=obj --triple=riscv32 rv32-f2-s.s -o rv32-f2-s.o
llvm-mc --filetype=obj --triple=riscv32 rv32-f3-s.s -o rv32-f3-s.o
llvm-mc --filetype=obj --triple=riscv64 f1-s.s -o f1-s.o
llvm-mc --filetype=obj --triple=riscv64 f1-c.s -o f1-c.o
llvm-mc --filetype=obj --triple=riscv64 f2.s   -o f2.o
llvm-mc --filetype=obj --triple=riscv64 f2-s.s -o f2-s.o
llvm-mc --filetype=obj --triple=riscv64 f3.s   -o f3.o
llvm-mc --filetype=obj --triple=riscv64 f3-s.s -o f3-s.o
```
Additional `RUN:` lines not repeated here: 26.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `rm`
- Lit command count: `36`.
- Check prefixes/signals: `ZICFILP`, `REPORT-WARN`, `REPORT-ERROR`, `INVALID`, `CONFLICT`, `FORCE-CONFLICT`, `OVERRIDE`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.note.gnu.property`, `.text`.
- symbols/labels: `_start`, `f1`, `f2`, `f3`, `ndesc_begin`, `ndesc_end`.
