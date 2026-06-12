# Research: sources/linux/arch/powerpc/kernel/vdso/note.S

## Purpose
This file injects ELF note metadata into the vDSO image, including the kernel version note and the build salt note.

## Important APIs/Data Structures
- Local macros `ASM_ELF_NOTE_BEGIN` and `ASM_ELF_NOTE_END` format ELF note sections.
- Emits `.note.kernel-version` containing `LINUX_VERSION_CODE`.
- Expands `BUILD_SALT` from the build system.

## Control Flow
At assembly time the file emits note sections into the final object; there is no runtime control flow. The linker scripts later place `*.note.*` into the PT_NOTE segment.

## Dependencies
- Build-time headers `linux/uts.h`, `linux/version.h`, and `linux/build-salt.h`.
- vDSO linker scripts must include `.note.*` sections and PT_NOTE program headers.

## Integration Points
- Supplies metadata inside the final vDSO ELF image for user-space inspection or tooling.
- Consumed only through the vDSO link process.

## Risks
- Mostly build-time/ABI metadata risk: removing or misformatting notes can break consumers expecting those ELF notes.

## Test/Build Signals
- Build-time only artifact generation.
- Correctness is visible by inspecting the resulting vDSO PT_NOTE contents.
