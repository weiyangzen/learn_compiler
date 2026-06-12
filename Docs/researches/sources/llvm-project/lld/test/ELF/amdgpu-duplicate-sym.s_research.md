# Research: sources/llvm-project/lld/test/ELF/amdgpu-duplicate-sym.s

## Purpose

`sources/llvm-project/lld/test/ELF/amdgpu-duplicate-sym.s` is an LLVM lld ELF lit test for AMDGPU duplicate symbol diagnostics. It drives AMDGPU ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `amdgpu`.
- Command surface: `llvm-mc`.
- Symbol fixtures include `xxx` plus local labels used by the assembly body.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines.

## Dependencies

- lit target feature `amdgpu`
- `llvm-mc`

## Integration Points

- AMDGPU ELF target handling for e_flags, ABI notes, globals, relocations, and target IDs.

## Risks

- AMDGPU metadata and relocation encodings are target-specific; generic ELF refactors can accidentally change note, flag, or relocation emission.

## Test and Build Signals

- Runs only when lit reports `amdgpu` support.
- Contains 2 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
