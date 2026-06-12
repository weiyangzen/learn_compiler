# Research: sources/linux/arch/x86/entry/vdso/common/note.S

## Purpose
Defines ELF note sections embedded into x86 vDSO images so user space can inspect kernel/version metadata in the mapped shared object.

## Important APIs/Data Structures
The file emits an ELF note via `ELFNOTE_START/ELFNOTE_END` named `Linux` containing `LINUX_VERSION_CODE`, and also emits `BUILD_SALT`. These become `.note*` sections later collected by the common vDSO linker script.

## Control Flow
There is no runtime control flow. Assembly directives only place note payloads into the appropriate sections for later linking into PT_NOTE segments.

## Dependencies
Depends on `<linux/build-salt.h>`, `<linux/version.h>`, and `<linux/elfnote.h>` macros. It is included directly by ABI-specific wrapper files like `vdso32/note.S` and `vdso64/note.S`.

## Integration Points
This is shared content for both 32-bit and 64-bit vDSO images and is referenced by the linker scripts that collect `.note.gnu.property` and `.note*` into explicit program headers.

## Risks
The file is simple, but changing note format or naming can break tooling or user-space expectations around vDSO introspection. Because the payload is embedded in every vDSO, mistakes replicate across all x86 ABIs.

## Test/Build Signals
Build signals are the presence of `.note` content in the linked vDSO debug images and no linker complaints about PT_NOTE layout. Runtime signals are mostly tooling-level, such as `readelf -n` showing the expected Linux note and build salt in the vDSO image.
