# Research: sources/llvm-project/lld/test/ELF/amdgpu-elf-flags.s

## Purpose

`sources/llvm-project/lld/test/ELF/amdgpu-elf-flags.s` is an LLVM lld ELF lit test for AMDGPU ELF e_flags validation. It drives AMDGPU ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `amdgpu`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- FileCheck prefixes used for expected output include `FIRSTLINK`, `SECONDLINK`, `FIRSTLINK-NEXT`, `SECONDLINK-NEXT`.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `amdgpu`
- fixture `Inputs/amdgpu-kernel-0.s`
- fixture `Inputs/amdgpu-kernel-1.s`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- lld ELF driver

## Integration Points

- AMDGPU ELF target handling for e_flags, ABI notes, globals, relocations, and target IDs.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- AMDGPU metadata and relocation encodings are target-specific; generic ELF refactors can accidentally change note, flag, or relocation emission.

## Test and Build Signals

- Runs only when lit reports `amdgpu` support.
- Contains 5 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
