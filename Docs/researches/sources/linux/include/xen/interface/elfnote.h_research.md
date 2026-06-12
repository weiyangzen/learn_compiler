# Research: sources/linux/include/xen/interface/elfnote.h

## Purpose
This public Xen ABI header defines numeric ELF note types used by Xen loaders, kernels, crash dump code, and dump-core tools.

## Important APIs/Data Structures
The file is entirely macro definitions. Main boot-note constants cover info strings, entry point, hypercall page, virtual base, physical-address offset, Xen version, guest OS/version, loader, PAE mode, feature strings, BSD symbol table request, hypervisor hole start, L1 MFN validity, suspend cancellation, init p2m location, module start PFN support, supported features, physical 32-bit entry, and PVH physical relocation constraints. `XEN_ELFNOTE_MAX` tracks the highest standard boot note. Additional constants define crash info/register notes and dump-core notes.

## Control Flow
Build tools or kernel assembly emit PT_NOTE entries named `Xen` with these types. Xen or toolstack loaders parse the notes to decide how to load and start a guest kernel, which features are required/supported, where to place mappings, and how to handle PVH relocation. Crash/dump tools emit or parse the crash and dump-core note ranges.

## Dependencies
There are no includes besides the guard. The definitions depend on the Xen public ELF-note ABI and are primarily used by x86 binaries according to the file comments.

## Integration Points
It integrates guest kernel images, boot loaders/toolstacks, Xen's domain builder, kexec/kdump crash note generation, and `xm dump-core` style dump parsing.

## Risks
Numeric note values are ABI and must not be renumbered. Some notes have string vs numeric payload expectations; emitting the wrong descriptor type can make a kernel unloadable. Relocation and p2m notes affect early boot memory layout, so incorrect values can fail before normal diagnostics are available.

## Test/Build Signals
Build signals include kernel/tool code assembling ELF notes with these constants. Runtime/tooling signals include Xen accepting the image, required feature negotiation succeeding, PVH relocation constraints being honored, and crash/dump tools recognizing the note ranges.
