# Research: sources/llvm-project/lld/test/ELF/aarch64-funcinit64.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-funcinit64.s` is an LLVM lld ELF lit test for AArch64 64-bit function initializer relocations. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_IRELATIVE`, `R_AARCH64_FUNCINIT64`.
- Symbol fixtures include `foo` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `ERR`, `CHECK`.
- Topic-specific data includes `IRELATIVE`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `not`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- IFUNCs require special PLT/IPLT and dynamic relocation handling; incorrect symbol visibility can change relocation type or resolver address.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 6 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
