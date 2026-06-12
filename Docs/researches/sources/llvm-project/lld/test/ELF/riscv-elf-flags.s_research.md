# Research: sources/llvm-project/lld/test/ELF/riscv-elf-flags.s

## Purpose
validates RISC-V ELF header flag merging and diagnostics. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-n`, `-m`, `-b`, `-h`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
echo -n "BLOB" > %t.binary
ld.lld -m elf64lriscv -b binary %t.binary -o %t.out
llvm-readobj -h %t.out | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`
- Lit command count: `3`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.
