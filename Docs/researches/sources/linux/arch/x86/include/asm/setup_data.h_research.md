# Research: sources/linux/arch/x86/include/asm/setup_data.h

## Purpose
Provides a thin wrapper/ABI header for boot/setup handoff data. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pci_setup_rom`, `setup_data`, `efi_setup_data`
- Notable macros/constants: `_ASM_X86_SETUP_DATA_H`

## Control Flow
Macro definitions such as `_ASM_X86_SETUP_DATA_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `uapi/asm/setup_data.h`
- Data/type definitions referenced directly: `pci_setup_rom`, `setup_data`, `efi_setup_data`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pci_setup_rom`, `setup_data`, `efi_setup_data`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere setup_data.h is included.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
