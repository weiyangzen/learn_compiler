# Research: sources/llvm-project/lld/test/ELF/amdgpu-elf-flags-err.s

## Purpose

`sources/llvm-project/lld/test/ELF/amdgpu-elf-flags-err.s` is an LLVM lld ELF lit test for AMDGPU ELF e_flags diagnostics. It drives AMDGPU ELF assembly or object fixtures through the linker and records the expected diagnostic and failure paths with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `amdgpu`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `FileCheck`.
- FileCheck prefixes used for expected output include `CHECK`.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file.

## Dependencies

- lit target feature `amdgpu`
- fixture `Inputs/amdgpu-kernel-0.s`
- fixture `Inputs/amdgpu-kernel-1.s`
- `llvm-mc`
- `ld.lld`
- `not`
- `FileCheck`
- lld ELF driver

## Integration Points

- AMDGPU ELF target handling for e_flags, ABI notes, globals, relocations, and target IDs.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Diagnostic wording and ordering are part of the contract; broad linker changes can fail this test even when failure is still detected.
- AMDGPU metadata and relocation encodings are target-specific; generic ELF refactors can accidentally change note, flag, or relocation emission.

## Test and Build Signals

- Runs only when lit reports `amdgpu` support.
- Contains 3 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
