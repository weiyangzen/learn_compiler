# Research: sources/llvm-project/lld/test/ELF/aarch64-reloc-pauth-ro.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-reloc-pauth-ro.s` is an LLVM lld ELF lit test for AArch64 pointer-auth relocation placement in read-only output. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_AARCH64_AUTH_ABS64`.
- Symbol fixtures include `foo` plus local labels used by the assembly body.
- Section fixtures exercise `.ro`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `PAuth`, `ABS64` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/shared2.s`
- `llvm-mc`
- `ld.lld`
- `not`
- `FileCheck`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
