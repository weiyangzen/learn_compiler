# Research: sources/llvm-project/lld/test/ELF/copy-in-shared.s

## Purpose
Ensures lld rejects copy-relocation-style absolute references when producing a shared object.

## Important APIs/Data Structures
Uses a `.quad foo` reference to an object symbol supplied by a companion shared library, creating an `R_X86_64_64` relocation in shared output.

## Control Flow
`Inputs/copy-in-shared.s` is built into a DSO, this file is assembled, and `ld.lld -shared` is expected to fail. FileCheck validates the PIC diagnostic.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`; companion input is `Inputs/copy-in-shared.s`.

## Integration Points
Covers lld's shared-output relocation legality checks and refusal to create copy relocations for DSOs.

## Risks
Allowing the relocation would make a non-PIC shared object with runtime relocation semantics that ELF shared libraries cannot safely use.

## Test/Build Signals
The link fails with `relocation R_X86_64_64 cannot be used against symbol 'foo'; recompile with -fPIC`.
