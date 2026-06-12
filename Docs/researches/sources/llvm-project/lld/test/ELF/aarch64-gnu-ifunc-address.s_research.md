# Research: sources/llvm-project/lld/test/ELF/aarch64-gnu-ifunc-address.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-gnu-ifunc-address.s` is an LLVM lld ELF lit test for AArch64 GNU IFUNC address materialization. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test that when we take the address of a preemptible ifunc in a shared object; we get R_AARCH64_GLOB_DAT to the symbol as it could be defined in another; # myfunc's got entry = page(0x20330)-page(0x10284) + 0x330 = 65536 + 816.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`.
- Relocation names asserted or emitted in the test include `R_AARCH64_GLOB_DAT`.
- Symbol fixtures include `myfunc`, `main` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK-RELOCS`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-RELOCS-NEXT`.
- Topic-specific data includes `IFUNC`, `GOT`, `ADR` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-readobj`
- lld ELF driver
- GNU IFUNC/IPLT/IRELATIVE machinery

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- IFUNCs require special PLT/IPLT and dynamic relocation handling; incorrect symbol visibility can change relocation type or resolver address.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
