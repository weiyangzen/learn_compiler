# Research: sources/linux/arch/powerpc/kernel/note.S

## Purpose
Defines a PowerPC ELF note embedded in the kernel image to advertise architecture capability bits to bootloaders or other consumers before the kernel executes.

## Important APIs/Data Structures
The main artifact is the `ELFNOTE(PowerPC, PPC_ELFNOTE_CAPABILITIES, ...)` record. The only capability currently surfaced here is `PPCCAP_ULTRAVISOR_BIT`, which is set when `CONFIG_PPC_POWERNV` is enabled and indicates that the binary knows how to run on ultravisor-enabled systems.

## Control Flow
There is no runtime control flow in the normal sense. The assembler emits a static note section at build time whose payload is a capability bitmap constant derived from configuration.

## Dependencies
Depends on the generic ELF note macros from `linux/elfnote.h`, PowerPC-specific note numbering from `asm/elfnote.h`, and the PowerNV configuration guard that controls the ultravisor-capable bit.

## Integration Points
The note is consumed outside normal kernel execution by loaders or tooling that inspect ELF metadata. It provides a low-friction contract for deciding whether a kernel image is safe to run on an ultravisor-enabled machine.

## Risks
The risk is mostly metadata drift: if the kernel’s real ultravisor behavior changes but the note bit does not, loaders may incorrectly allow or reject boot. Because this is static metadata, mistakes are silent until a boot environment actually depends on the note.

## Test/Build Signals
Build signals are the presence of the note section and the `CONFIG_PPC_POWERNV` setting that flips bit 0. Runtime evidence is indirect: a capable bootloader can inspect the note and gate boot accordingly. Verification is usually done by inspecting the built ELF notes rather than by kernel self-tests.
