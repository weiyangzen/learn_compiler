# Research: sources/linux/arch/x86/entry/vdso/vdso64/note.S

## Purpose
Provides the 64-bit vDSO’s note-section object by including the shared note assembly.

## Important APIs/Data Structures
The file only includes `common/note.S`, inheriting the Linux ELF note and build-salt payload.

## Control Flow
No standalone runtime or build logic exists beyond preprocessing the include.

## Dependencies
Depends on the shared note implementation and the 64-bit vDSO build selecting this wrapper.

## Integration Points
This wrapper lets the 64-bit image reuse common note content without duplicating the source body.

## Risks
Only include-path drift or accidental divergence from the shared wrapper pattern would matter here.

## Test/Build Signals
Signals are successful assembly into the 64-bit image and visible PT_NOTE content in the linked vDSO.
