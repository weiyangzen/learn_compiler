# Research: sources/llvm-project/lld/test/ELF/riscv-attributes.s

## Purpose
validates RISC-V attribute section propagation, validation, and placement. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-e`, `-S`, `-l`, `--arch-specific`, `-r`, `--fatal-warnings`, `-A`.
- ELF sections inspected or constructed: `.riscv.attributes`.
- Assembler-defined or checked symbol data includes: `.Lbegin`, `.Lend`.
- Assembler directives used as data structures: `.attribute`, `.attribute`, `.attribute`, `.attribute`, `.attribute`, `.attribute`, `.attribute`, `.section`, `.byte`, `.long`, `.asciz`, `.byte`.
- FileCheck prefixes encode expected output contracts: `HDR`, `CHECK`, `CHECK2`, `UNRECOGNIZED_EXT1`, `UNRECOGNIZED_EXT2`, `UNRECOGNIZED_VERSION`, `CHECK3`, `INVALID_ARCH1`, `STACK_ALIGN`, `ATOMIC_ABI_ERROR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 a.s -o a.o
ld.lld -e 0 a.o -o out 2>&1 | count 0
llvm-readelf -S -l --arch-specific out | FileCheck %s --check-prefixes=HDR,CHECK
ld.lld -e 0 a.o a.o -o out1 2>&1 | count 0
llvm-readobj --arch-specific out1 | FileCheck %s
ld.lld -r a.o a.o -o out1 2>&1 | count 0
llvm-readobj --arch-specific out1 | FileCheck %s
llvm-mc -filetype=obj -triple=riscv64 b.s -o b.o
llvm-mc -filetype=obj -triple=riscv64 c.s -o c.o
```
Additional `RUN:` lines not repeated here: 53.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `not`, `rm`
- Lit command count: `63`.
- Check prefixes/signals: `HDR`, `CHECK`, `CHECK2`, `UNRECOGNIZED_EXT1`, `UNRECOGNIZED_EXT2`, `UNRECOGNIZED_VERSION`, `CHECK3`, `INVALID_ARCH1`, `STACK_ALIGN`, `ATOMIC_ABI_ERROR`, `ATOMIC_ABI_ERROR-NEXT`, `ATOMIC_ABI_INVALID`, `A6C_A6S`, `A6S_A7`, `UNKNOWN_A6C`, `UNKNOWN_NONE` and 10 more
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.riscv.attributes`.
- symbols/labels: `.Lbegin`, `.Lend`.
