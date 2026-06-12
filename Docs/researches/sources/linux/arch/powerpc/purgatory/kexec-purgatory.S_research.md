# Research: sources/linux/arch/powerpc/purgatory/kexec-purgatory.S

## Purpose
Wraps the linked purgatory payload as read-only binary data inside the final kernel object and exports its start and size symbols.

## Important APIs/Data Structures
Exports `kexec_purgatory` and `kexec_purgatory_size`. The payload itself is inserted with `.incbin "arch/powerpc/purgatory/purgatory.ro"` into `.rodata`.

## Control Flow
There is no runtime control flow here. At link time the assembler emits the purgatory blob, marks the start label, computes the end-start difference, and stores that size in a global quadword.

## Dependencies
Depends on the `purgatory.ro` artifact produced by the directory Makefile and on consumers in the kexec path that look up the exported symbols.

## Integration Points
Acts as the bridge between the standalone purgatory image and the rest of the PowerPC kernel/kexec code that needs a pointer and length for later patching/copying.

## Risks
The path passed to `.incbin` and the assumed binary format must stay aligned with the Makefile output. Any mismatch breaks embedding silently or at assembly time.

## Test/Build Signals
Build success means the assembler can find `purgatory.ro` and export both globals. Runtime users should observe a non-zero `kexec_purgatory_size` matching the linked trampoline image.
