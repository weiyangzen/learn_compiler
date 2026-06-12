# Research: sources/linux/arch/x86/purgatory/kexec-purgatory.S

## Purpose
This file embeds the fully linked purgatory binary into a normal kernel object so the kexec code can carry it as a data blob.

## Important APIs/Data Structures
- `kexec_purgatory` is the start label for the embedded blob.
- `kexec_purgatory_size` stores the byte size computed from the `.incbin` range.

## Control Flow
- There is no runtime logic here; assembly emits the contents of `arch/x86/purgatory/purgatory.ro` into `.rodata`.

## Dependencies
- Depends on the Makefile having already produced `purgatory.ro`.

## Integration Points
- Acts as the bridge between the standalone purgatory build artifact and the in-kernel kexec code that ships it to the next kernel.

## Risks
- If the external purgatory image format changes unexpectedly, the embedded blob and size would still build but no longer match consumer expectations.

## Test/Build Signals
- Build success depends on the generated `purgatory.ro` artifact being present.
