# Research: sources/linux/arch/arm/mach-socfpga/socfpga.c

## Purpose
This file is the main SoCFPGA machine-registration and base-initialization unit. It maps core manager blocks, initializes optional ECC helpers, registers reset control, and provides restart handlers for Cyclone V and Arria10 variants.

## Important APIs/Data Structures
Important global state includes `sys_manager_base_addr`, `rst_manager_base_addr`, `sdr_ctl_base_addr`, and `socfpga_cpu1start_addr`. Key functions are `socfpga_sysmgr_init()`, `socfpga_init_irq()`, `socfpga_arria10_init_irq()`, `socfpga_cyclone5_restart()`, and `socfpga_arria10_restart()`, plus the two `DT_MACHINE_START` descriptors.

## Control Flow
IRQ init first calls `irqchip_init()`, then `socfpga_sysmgr_init()` to find and map the system, reset, and SDR controller managers from DT while loading the `cpu1-start-addr` property. It optionally invokes the L2 and OCRAM ECC initialization helpers depending on configuration, then calls `socfpga_reset_init()`. Restart handlers read the correct reset-manager control register, set either the warm or cold reset request bit, and write it back.

## Dependencies
It depends on DT nodes for system, reset, and SDR managers, optional EDAC feature symbols, reset-controller infrastructure, and the shared declarations from `core.h`. It also relies on cache synchronization of `socfpga_cpu1start_addr` because secondary CPUs consume it outside normal coherency assumptions.

## Integration Points
This file is the root integration point for the entire SoCFPGA subset. `platsmp.c`, `pm.c`, `l2_cache.c`, and `ocram.c` all depend on the globals initialized here, and the machine descriptors make it the entry point for DT-based boot.

## Risks
If DT properties such as `cpu1-start-addr` are missing or wrong, SMP boot fails later in opaque ways. The init ordering also matters: dependent code expects manager bases to be valid before ECC or suspend setup runs.

## Test/Build Signals
Build signals include correct linkage with reset, ECC, and machine-descriptor infrastructure. Runtime validation is successful IRQ controller init, restart behavior, optional ECC bring-up, and secondary CPU startup on matching DTs.
