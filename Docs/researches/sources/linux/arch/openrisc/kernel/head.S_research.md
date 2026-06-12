# Research: sources/linux/arch/openrisc/kernel/head.S

## Purpose
Earliest OpenRISC boot assembly. It starts the machine, brings up MMU/cache state, installs low-level fault handlers, clears BSS, and releases secondary CPUs.

## Important APIs/Data Structures
- declarations: `ENTRY`
- macros/constants: `tophys`, `CLEAR_GPR`, `LOAD_SYMBOL_2_GPR`, `UART_BASE_ADD`, `EXCEPTION_SR`, `SYSCALL_SR`, `SPR_SHADOW_GPR`, `EMERGENCY_PRINT_STORE_GPR4`, `EMERGENCY_PRINT_LOAD_GPR4`, `EMERGENCY_PRINT_STORE_GPR5`
- assembly labels: `_dispatch_bus_fault`, `_dispatch_do_dpage_fault`, `_dispatch_do_ipage_fault`, `_start`, `clear_bss`, `enable_ic`, `enable_dc`, `flush_tlb`, `enable_mmu`, `_fdt_found`

## Control Flow
Execution begins at the reset entry, sets up minimal CPU state, clears memory and exception vectors, enables caches/MMU in stages, and then jumps into `start_kernel` or the secondary CPU rendezvous path.

## Dependencies
- Direct includes: `linux/linkage.h`, `linux/threads.h`, `linux/errno.h`, `linux/init.h`, `linux/serial_reg.h`, `linux/pgtable.h`, `asm/processor.h`, `asm/page.h`

## Integration Points
- Exposes declarations such as `ENTRY` to other OpenRISC translation units.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Early boot assembly has almost no safety net. Errors in MMU enable, BSS clearing, exception-vector setup, or secondary CPU release usually fail before the console is reliable.

## Test/Build Signals
The main build signal is successful assembly plus boot/runtime exercise of the relevant path, since most defects surface only when the generated image executes on hardware or emulation.
