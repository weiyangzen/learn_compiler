# Research: sources/linux/arch/x86/boot/pm.c

## Purpose
Prepares the machine for leaving real mode and entering 32-bit protected mode. It handles firmware hooks, A20 enabling, interrupt masking, descriptor-table setup, and the final call into the mode-switch assembly stub.

## Important APIs/Data Structures
- `realmode_switch_hook` invokes the boot-protocol real-mode callback if present, else disables interrupts and NMI directly.
- `mask_all_interrupts` programs the legacy PIC masks.
- `reset_coprocessor` clears asserted FPU IGNNE state via ports `0xf0`/`0xf1`.
- `setup_gdt` and `setup_idt` install a flat bootstrap GDT and a null IDT.
- `go_to_protected_mode` orchestrates the full handoff and calls `protected_mode_jump`.

## Control Flow
The transition starts by honoring any bootloader-provided real-mode switch hook or, failing that, disabling interrupts itself. It then enables A20, resets the coprocessor latch, masks both PICs, loads a null IDT and an aligned bootstrap GDT, and finally passes the 32-bit kernel entry address plus `boot_params` pointer into `protected_mode_jump`.

## Dependencies
Depends on `boot.h`, x86 descriptor definitions, A20 and die helpers from the wider setup code, and the final assembly transition in `pmjump.S`.

## Integration Points
This file is the last C layer before the CPU changes execution mode. Everything gathered in `main.c` culminates in this handoff to the 32-bit entrypoint embedded in the boot header.

## Risks
Errors here are catastrophic and often silent because the console environment is about to disappear. The code also carries hardware- and hypervisor-specific workarounds, such as static GDT storage for Xen HVM and a bootstrap TSS for Intel VT.

## Test/Build Signals
Build signal is successful linkage with `protected_mode_jump`. Runtime signal is progression out of real mode and arrival at the 32-bit kernel entry without triple-faulting.
