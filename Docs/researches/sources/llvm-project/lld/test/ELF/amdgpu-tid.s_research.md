# Research: sources/llvm-project/lld/test/ELF/amdgpu-tid.s

## Purpose

`sources/llvm-project/lld/test/ELF/amdgpu-tid.s` is an LLVM lld ELF lit test for AMDGPU target ID metadata handling. It drives AMDGPU ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `amdgpu`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- FileCheck prefixes used for expected output include `XNACK-OFF`, `XNACK-ON`, `XNACK-INCOMPATIBLE`, `SRAMECC-OFF`, `SRAMECC-ON`, `SRAMECC-INCOMPATIBLE`, `GENERICV1`, `GENERICV2`, `GENERIC-INCOMPATIBLE`.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `amdgpu`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `not`
- lld ELF driver

## Integration Points

- AMDGPU ELF target handling for e_flags, ABI notes, globals, relocations, and target IDs.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- AMDGPU metadata and relocation encodings are target-specific; generic ELF refactors can accidentally change note, flag, or relocation emission.

## Test and Build Signals

- Runs only when lit reports `amdgpu` support.
- Contains 37 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
