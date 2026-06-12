# Research: sources/linux/arch/mips/econet/init.c

## Purpose
- Provides the complete early-boot bring-up path for EcoNet EN75xx-style systems: early console, reset hook, DT-based memory setup, IRQ initialization, SMP_UP registration, and timer initialization.

## Important APIs and Data Structures
- `hw_reset()` asserts a reset bit through `CR_AHB_RSTCR`.
- Boot hooks are `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `get_system_type()`, `arch_init_irq()`, and `plat_time_init()`.
- Fixed constants define the early UART base and reset register addresses.

## Control Flow
- `prom_init()` enables early 8250 printk and installs `_machine_restart`.
- `plat_mem_setup()` sets the I/O-port base, fetches the FDT, panics if absent, then runs DT architecture and memory scans.
- `device_tree_init()` unflattens the tree and installs UP-style SMP ops.
- IRQ and timer initialization are straightforward wrappers around `irqchip_init()`, `of_clk_init(NULL)`, and `timer_probe()`.

## Dependencies
- Depends on a valid DTB supplied via `get_fdt()`, OF clock support, IRQ chip initialization, and generic timer probing.

## Integration Points
- Supplies all primary MIPS platform hooks for this architecture slice.

## Risks
- Boot is completely DT-dependent; `plat_mem_setup()` panics immediately if no DTB is available.
- Reset support is a single register write with no verification path.

## Test/Build Signals
- Signals include early serial output, successful DT memory scan, IRQ controller registration, and timer probe on EcoNet hardware.
