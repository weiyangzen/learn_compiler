# Research: sources/llvm-project/lld/test/ELF/arm-adr-err.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-adr-err.s` is an LLVM lld ELF lit test for ARM ADR diagnostic handling. It drives ARM ELF assembly or object fixtures through the linker and records the expected diagnostic and failure paths with FileCheck-style assertions.

Inline test notes emphasize: Check that we error when the immediate for the add or sub is not encodeable.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_ARM_ALU_PC_G0`, `R_ARM_LDRS_PC_G0`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.os0`, `.os1`, `.os2`.
- FileCheck prefixes used for expected output include `CHECK`.
- Topic-specific data includes `ADR`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file.

## Dependencies

- lit target feature `arm`
- `llvm-mc`
- `ld.lld`
- `not`
- `FileCheck`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Diagnostic wording and ordering are part of the contract; broad linker changes can fail this test even when failure is still detected.
- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 2 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
