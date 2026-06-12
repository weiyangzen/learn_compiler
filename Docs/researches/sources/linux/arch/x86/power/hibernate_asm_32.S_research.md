# Research: sources/linux/arch/x86/power/hibernate_asm_32.S

## Purpose
This assembly file implements the 32-bit low-level hibernation suspend and restore path, including copying the saved image back into place without relying on a mutable stack.

## Important APIs/Data Structures
- `swsusp_arch_suspend` saves volatile register state and CR3 before calling `swsusp_save`.
- `restore_image` prepares registers for the relocated restore trampoline.
- `core_restore_code` is the copied-to-safe-page loop that switches to temporary tables and copies each page from the pbe list.
- `restore_registers` returns to the restored kernel’s original page tables and register state.

## Control Flow
- Suspend records general registers, flags, and CR3 and then calls the common save routine.
- Resume jumps into relocated restore code, switches to temporary page tables, disables PGE if needed, copies all saved pages through the `restore_pblist`, and jumps to the restored kernel’s `restore_registers`.
- The final restore path reloads the saved stack and registers, restores the GDT descriptor, clears `in_suspend`, and returns into restored C code.

## Dependencies
- Depends on shared symbols from `cpu.c`, `hibernate.c`, and the hibernation page-buffer list definitions.

## Integration Points
- This is the 32-bit assembly half of the hibernation restore protocol paired with `hibernate_32.c`.

## Risks
- The code must avoid stack or mutable non-nosave data during the copy loop because it overwrites the current kernel image in place.
- Register conventions must stay synchronized with the C-side metadata layout.

## Test/Build Signals
- Built as `hibernate_asm_32.o` under `CONFIG_HIBERNATION` on 32-bit builds.
