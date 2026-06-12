# Research: sources/linux/arch/x86/boot/pmjump.S

## Purpose
Implements the actual instruction-level jump from 16-bit real mode into flat 32-bit protected mode.

## Important APIs/Data Structures
- `protected_mode_jump` accepts the 32-bit entrypoint in `%eax` and the `boot_params` pointer in `%edx`.
- Local label `.Lin_pm32` runs after the far jump as the first flat 32-bit code.

## Control Flow
The stub preserves the `boot_params` pointer in `%esi`, computes the linear address of its own far-jump target, and sets CR0.PE to enable protected mode. It then performs a literal far jump to `__BOOT_CS:.Lin_pm32`. In 32-bit mode it loads flat data segments, adjusts the stack, loads the task register and clears most general registers, then jumps through `%eax` to the configured 32-bit kernel entrypoint.

## Dependencies
Depends on boot segment constants from `asm/boot.h`, CR0 flag definitions, and the GDT entries loaded earlier by `pm.c`.

## Integration Points
This is the hard boundary between setup C code and the 32-bit startup code reached via `code32_start`. `pm.c` prepares all state and then transfers control here.

## Risks
Any mismatch between the loaded GDT descriptors and the segment constants used here causes immediate failure. The stub also assumes the caller already disabled interrupts and established a valid but temporary stack.

## Test/Build Signals
Build signal is successful mixed 16-bit/32-bit assembly with the exported `protected_mode_jump` symbol. Runtime signal is reaching the 32-bit entrypoint without a fault during the CR0 update or far jump.
