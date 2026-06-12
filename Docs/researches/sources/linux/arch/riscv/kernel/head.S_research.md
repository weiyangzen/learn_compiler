# Research: sources/linux/arch/riscv/kernel/head.S

## Purpose
Contains the earliest RISC-V kernel boot assembly: image header emission, optional EFI PE header inclusion, MMU relocation enablement, primary and secondary hart entry, early trap setup, and register reset.

## Important APIs/Data Structures
- Entry symbols `_start` and `_start_kernel`.
- MMU helper `relocate_enable_mmu`.
- Secondary entry `secondary_start_sbi` plus spinwait/shared startup coordination.
- Local helpers `.Lsetup_trap_vector`, `.Lsecondary_park`, and `reset_regs`.
- Includes `efi-header.S` and uses `head.h`-related symbols such as `__cpu_spinwait_*` arrays and `hart_lottery`.

## Control Flow
`_start` emits the Linux image header and optionally the EFI header before jumping into `_start_kernel`. The primary path masks interrupts, performs M-mode-specific PMP and register reset work if needed, disables FPU/vector state, arbitrates boot-hart selection for spinwait boot, clears BSS, initializes page tables via `setup_vm`, selects the device tree pointer, and relocates into virtual addressing through `relocate_enable_mmu`. The secondary path enters through `secondary_start_sbi`, loads idle task and stack pointers from SBI boot data, optionally enables MMU, installs the real trap vector, optionally negotiates user CFI firmware support, and calls `smp_callin`. Failure paths park the hart in a `wfi` loop. `reset_regs` clears integer, FP, and vector register state before normal kernel execution proceeds.

## Dependencies
Depends on generated offset constants, page-table symbols, CSR macros, image header definitions, EFI header content, shadow call stack helpers, user CFI feature toggles, and secondary-boot data from CPU ops code.

## Integration Points
This file is the first executable code for the architecture and hands control to C initialization after establishing memory translation and per-hart context. It directly interfaces with `cpu_ops_sbi.c`, `cpu_ops_spinwait.c`, `entry.S`, EFI loader expectations, and early command-line/user CFI policy.

## Risks
- Early boot assembly is configuration-dense and unforgiving; symbol/layout drift can prevent boot entirely.
- MMU relocation depends on exact satp, trampoline, and virtual offset calculations.
- Secondary CPU entry depends on correct boot-data publication from the chosen CPU ops backend.

## Test/Build Signals
- Major config gates include `CONFIG_EFI`, `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_RISCV_M_MODE`, `CONFIG_RISCV_BOOT_SPINWAIT`, and user CFI support.
- Successful boot on primary and secondary harts is the practical validation signal.
