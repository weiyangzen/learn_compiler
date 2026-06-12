# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-leb128.s

## Purpose
validates RISC-V LEB128 relocation processing. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-mattr=+relax`, `-r`, `-x`, `-shared`, `--gc-sections`, `--noinhibit-exec`, `-z`, `--threads=1`.
- Relocation records named in the test: `R_RISCV_SET_ULEB128`, `R_RISCV_SUB_ULEB128`, `R_RISCV_SUB64`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `w1`, `w2`, `x1`, `x2`, `.LLSDA0`.
- Assembler directives used as data structures: `.cfi_startproc`, `.cfi_lsda`, `.cfi_endproc`, `.section`, `.section`, `.section`, `.reloc`, `.reloc`, `.byte`, `.uleb128`, `.uleb128`, `.uleb128`.
- FileCheck prefixes encode expected output contracts: `REL`, `CHECK`, `CHECK-NEXT`, `CHECK127`, `CHECK127-NEXT`, `CHECK128`, `SUB`, `UNPAIRED`, `OVERFLOW`, `PREEMPTABLE`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax a.s -o a.o
llvm-readobj -r -x .gcc_except_table -x .debug_rnglists -x .debug_loclists a.o | FileCheck %s --check-prefix=REL
ld.lld -shared --gc-sections --noinhibit-exec a.o -o a.so
llvm-readelf -x .gcc_except_table -x .debug_rnglists -x .debug_loclists a.so | FileCheck %s
ld.lld -shared --gc-sections -z dead-reloc-in-nonalloc=.debug_loclists=0x7f a.o -o a127.so
llvm-readelf -x .debug_loclists a127.so | FileCheck %s --check-prefix=CHECK127
not ld.lld -shared --gc-sections -z dead-reloc-in-nonalloc=.debug_loclists=0x80 a.o 2>&1 | FileCheck %s --check-prefix=CHECK128
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax sub.s -o sub.o
not ld.lld -shared sub.o 2>&1 | FileCheck %s --check-prefix=SUB
```
Additional `RUN:` lines not repeated here: 10.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`, `rm`.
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
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`, `rm`
- Lit command count: `20`.
- Check prefixes/signals: `REL`, `CHECK`, `CHECK-NEXT`, `CHECK127`, `CHECK127-NEXT`, `CHECK128`, `SUB`, `UNPAIRED`, `OVERFLOW`, `PREEMPTABLE`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_SET_ULEB128`, `R_RISCV_SUB_ULEB128`, `R_RISCV_SUB64`.
- sections: `.text`.
- symbols/labels: `w1`, `w2`, `x1`, `x2`, `.LLSDA0`.
