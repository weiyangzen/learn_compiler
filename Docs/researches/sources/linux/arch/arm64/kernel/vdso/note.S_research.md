# Research: sources/linux/arch/arm64/kernel/vdso/note.S

## Purpose
- Supplies ELF note sections that are packaged into the arm64 vDSO PT_NOTE segment.
- Publishes kernel version/build metadata and AArch64 feature note data to userspace consumers.

## Important APIs/Data Structures
- `ELFNOTE_START/ELFNOTE_END` emits a Linux note containing `LINUX_VERSION_CODE`.
- `BUILD_SALT` embeds build-salt metadata.
- `emit_aarch64_feature_1_and` adds architecture feature-note content.

## Control Flow
- Purely declarative assembly; contributes note sections to the linked vDSO image.

## Dependencies
- Depends on ELF note macros, build-salt infrastructure, and assembler support for arm64 feature note emission.

## Integration Points
- The linker script includes `.note.*` into the vDSO PT_NOTE segment.
- Userland loaders or diagnostics can inspect these notes without executing code.

## Risks
- Note alignment and segment placement must remain compatible with the vDSO linker script.
- Removing feature-note emission could weaken userspace feature discovery for the mapped vDSO object.

## Test/Build Signals
- The file’s only effect is through the linked ELF metadata, so validation typically happens by inspecting the final vDSO image rather than runtime behavior.
