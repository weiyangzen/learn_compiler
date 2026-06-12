# Research: sources/linux/arch/x86/entry/vdso/vdso32/note.S

## Purpose
Provides the 32-bit vDSO’s note-section source by delegating directly to the shared `common/note.S` implementation.

## Important APIs/Data Structures
The file contains only `#include "common/note.S"`. That inclusion emits the ELF note and build-salt payload used by the final 32-bit vDSO image.

## Control Flow
There is no standalone logic in this wrapper. All behavior is inherited from the included shared source.

## Dependencies
Depends entirely on `vdso/common/note.S` and the common linker script collecting note sections. It is selected into the 32-bit image by `vdso32/Makefile`.

## Integration Points
This wrapper exists so the 32-bit image has its own object file while reusing shared note content. It keeps the directory-local object list simple without duplicating assembly.

## Risks
The wrapper is trivial; the only realistic risk is include-path drift or accidental divergence from the shared note implementation expected by other ABI wrappers.

## Test/Build Signals
Build signals are successful preprocessing and assembly into `note.o` for the 32-bit image. Runtime/tooling signals are the same as the shared note source: visible PT_NOTE content in the linked vDSO.
