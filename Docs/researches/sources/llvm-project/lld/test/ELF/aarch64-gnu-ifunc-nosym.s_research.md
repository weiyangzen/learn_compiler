# Research: sources/llvm-project/lld/test/ELF/aarch64-gnu-ifunc-nosym.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-gnu-ifunc-nosym.s` is an LLVM lld ELF lit test for AArch64 GNU IFUNC relocations without a named dynamic symbol. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Check that no __rela_iplt_end/__rela_iplt_start.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Symbol fixtures include `foo`, `bar`, `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NOT`.
- Topic-specific data includes `IFUNC`, `PLT` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- lld ELF driver
- GNU IFUNC/IPLT/IRELATIVE machinery

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- IFUNCs require special PLT/IPLT and dynamic relocation handling; incorrect symbol visibility can change relocation type or resolver address.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 3 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
