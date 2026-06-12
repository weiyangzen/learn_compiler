# Research: sources/llvm-project/lld/test/ELF/archive-thin-missing-member.s

## Purpose

`sources/llvm-project/lld/test/ELF/archive-thin-missing-member.s` is an LLVM lld ELF lit test for thin archive missing-member diagnostics. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected diagnostic and failure paths with FileCheck-style assertions.

Inline test notes emphasize: This test intentionally checks for fatal errors, and fatal errors aren't supported for testing when main is run twice; Test error when loading symbols from missing thin archive member; Test error when thin archive has symbol table but member is missing; Test error when thin archive is linked using --whole-archive but member is missing.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `llvm-mc`, `llvm-ar`, `ld.lld`, `not`, `FileCheck`.
- Symbol fixtures include `_Z1fi` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `XFAIL`, `ERR1`, `ERR2`.
- Topic-specific data includes `archive` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. Archive-oriented steps create regular or thin archives before invoking lld so member extraction can be observed. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file.

## Dependencies

- lit target feature `x86`
- `llvm-mc`
- `llvm-ar`
- `ld.lld`
- `not`
- `FileCheck`
- lld ELF driver

## Integration Points

- Archive symbol table scanning, lazy object extraction, and command-line grouping semantics in the ELF driver.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Diagnostic wording and ordering are part of the contract; broad linker changes can fail this test even when failure is still detected.
- Archive tests are order-dependent and can regress if lazy extraction or missing-index policy changes.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 10 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
