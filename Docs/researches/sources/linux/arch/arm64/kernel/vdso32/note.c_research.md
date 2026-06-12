# Research: sources/linux/arch/arm64/kernel/vdso32/note.c

## Purpose
- Emits ELF notes for the compat 32-bit vDSO image.

## Important APIs/Data Structures
- `ELFNOTE32("Linux", 0, LINUX_VERSION_CODE)` writes the version note.
- `BUILD_SALT` appends build-salt metadata.

## Control Flow
- Declarative C-side note emission only; no runtime control flow.

## Dependencies
- Depends on ELF note helper macros and build-salt support.

## Integration Points
- Included in the compat vDSO PT_NOTE segment by the compat linker script.

## Risks
- Like the 64-bit note file, correctness mostly concerns note formatting and linker placement.

## Test/Build Signals
- Small size and direct metadata emission make this a good binary-inspection target when validating compat vDSO notes.
