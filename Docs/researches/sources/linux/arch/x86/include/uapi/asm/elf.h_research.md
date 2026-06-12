# Research: sources/linux/arch/x86/include/uapi/asm/elf.h

## Purpose
Adds x86-specific ELF ABI data for extended processor state descriptions.

## Important APIs/Data Structures
The only local data structure is `struct x86_xfeat_component`, which describes xstate feature components in ELF-related contexts.

## Control Flow
Declarative only. Consumers use the structure when serializing or interpreting x86 extended-state metadata in ELF notes or core-dump related flows.

## Dependencies
Includes `linux/types.h` and complements generic ELF ABI handling elsewhere.

## Integration Points
Relevant to tooling and kernel/user ABI components that need x86 XSAVE feature component sizing or offsets in ELF artifacts.

## Risks
Even though the header is small, layout drift would break interoperability for core dump or note consumers that expect exact xstate component metadata.

## Test/Build Signals
Build signal is successful inclusion by ELF-related UAPI consumers. Runtime signal would show up in correct interpretation of x86 extended-state notes.
