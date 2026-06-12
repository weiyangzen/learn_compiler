# Research: sources/linux/arch/mips/ath79/setup.c

## Purpose
This file performs ath79-wide early setup: SoC identification, device-tree handoff, reset/PLL mapping, memory detection, halt/power-off installation, CPU clock reporting, and IRQ chip initialization.

## Important APIs/Data Structures
- `ath79_detect_sys_type()` decodes the revision ID into `ath79_soc`, `ath79_soc_rev`, and a printable `ath79_sys_type`.
- `plat_mem_setup()`, `plat_time_init()`, and `arch_init_irq()` are the core architecture hooks.
- `get_system_type()` exposes the assembled SoC string.
- `ath79_halt()` provides the low-level halt/power-off loop.

## Control Flow
Early memory setup sets the I/O port base, looks for an FDT either in firmware environment (`fdt_start`) or via `get_fdt()`, and if present passes it to `__dt_setup_arch()`. It then maps reset and PLL register blocks, identifies the exact SoC from the revision register, initializes DDR-controller helper state, probes memory within the bounds from `common.h`, and installs halt/power-off hooks. Later `plat_time_init()` initializes OF clocks, fetches the CPU node and its first clock, logs the CPU frequency, and programs `mips_hpt_frequency` to half the CPU rate. IRQ initialization is delegated entirely to `irqchip_init()`, reflecting ath79's device-tree-based interrupt-controller setup model.

## Dependencies
- Firmware environment helpers, OF/FDT clock and arch setup code, memblock/detect-memory infrastructure, and ath79 reset accessors.
- Register definitions in `ar71xx_regs.h` and SoC predicates from the ath79 machine headers.

## Integration Points
This file is the central early-boot coordinator for ath79 and depends on clocks from `clock.c`, reset/MMIO state from `common.c`, and firmware/DT information from `prom.c` and the bootloader.

## Risks
- Unknown revision IDs cause a hard panic, which is appropriate for unsupported silicon but unforgiving of incomplete ID tables.
- The bootloader must provide either a valid FDT or enough built-in DT support for `get_fdt()`; otherwise downstream device-tree-dependent initialization will be limited.
- OF clock lookup failure in `plat_time_init()` leaves the CPU clock unset for reporting and timer calibration.

## Test/Build Signals
- Boot logs should show the detected SoC string and CPU clock in MHz.
- Successful FDT handoff, memory detection, and IRQ chip initialization are required for normal ath79 bring-up.
