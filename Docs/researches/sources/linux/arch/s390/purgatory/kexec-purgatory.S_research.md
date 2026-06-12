# Research: sources/linux/arch/s390/purgatory/kexec-purgatory.S

## Purpose
Wraps the built purgatory binary as an ELF data object that the normal kernel can link and later
copy into a kexec image.

## Important APIs/Data Structures
The key symbols are `kexec_purgatory`, `kexec_purgatory_end`, and `kexec_purgatory_size`. The
`.incbin` directive pulls in `arch/s390/purgatory/purgatory.ro` verbatim.

## Control Flow
Control flow is purely declarative: the assembler emits the raw purgatory blob into `.rodata`, then
emits a size symbol derived from the label difference. There is no executable code path here.

## Dependencies
Depends on the preceding build stages that create `purgatory.ro`. It also depends on linker
visibility macros from `linux/linkage.h`.

## Integration Points
Integration is with the kernel’s kexec image builder, which needs a stable symbol pair and size to
locate the purgatory payload. This file is the bridge from freestanding purgatory binary to normal
kernel linkage.

## Risks
The main risk is build-order correctness: if `purgatory.ro` is stale, missing, or mismatched with
the expected layout, the embedded blob will be wrong even though this file itself assembles cleanly.
Because the payload is raw binary, ordinary source-level debugging is limited.

## Test/Build Signals
Build signals are explicit and strong: successful assembly requires the generated `purgatory.ro`
artifact, and `kexec_purgatory_size` is a direct measurable output used downstream.
