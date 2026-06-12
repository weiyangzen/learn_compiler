# Research: sources/linux/arch/arm/mach-socfpga/core.h

## Purpose
This header centralizes SoCFPGA reset-manager offsets, shared global MMIO pointers, ECC initializer declarations, and the external symbols used by SMP and suspend code. It is the common declaration layer for the directory.

## Important APIs/Data Structures
Important definitions are the reset-manager offsets for Cyclone V and Arria10, the warm/cold reset request bits, `RSTMGR_MPUMODRST_CPU1`, the global base pointers `sys_manager_base_addr`, `rst_manager_base_addr`, and `sdr_ctl_base_addr`, plus the externally visible assembly/C symbols `secondary_trampoline`, `secondary_trampoline_end`, `socfpga_sdram_self_refresh()`, `socfpga_sdram_self_refresh_sz`, and `socfpga_cpu1start_addr`.

## Control Flow
There is no local control flow, but the declarations enable control flow elsewhere: SMP code uses the trampoline symbols, suspend code uses the self-refresh routine and SDR base pointer, and restart code uses the reset-manager offsets and bits.

## Dependencies
It depends on MMIO types and broader ARM infrastructure headers. Each declaration assumes a corresponding definition in `socfpga.c`, `headsmp.S`, `self-refresh.S`, `l2_cache.c`, or `ocram.c`.

## Integration Points
This header is shared by nearly every C file in the directory. It is the common contract that keeps SMP, suspend, ECC, and restart code synchronized on addresses and global state.

## Risks
Because the file mixes platform globals, assembly symbols, and register constants, stale declarations can break several subsystems at once. The exposed global pointers also rely on `socfpga.c` initializing them before dependent code runs.

## Test/Build Signals
Build signals include all directory sources compiling and linking against the same declarations. Runtime validation includes correct reset requests, SMP startup, ECC init, and suspend self-refresh behavior.
