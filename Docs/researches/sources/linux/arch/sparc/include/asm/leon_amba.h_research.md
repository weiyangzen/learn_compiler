# Research: sources/linux/arch/sparc/include/asm/leon_amba.h

## Purpose
Defines LEON AMBA Plug-and-Play register maps, bus-discovery data structures, device/vendor IDs, and peripheral control/status bitfields.

## Important APIs/Data Structures
- Register/status macros for UART, GPTIMER, PS/2, and IRQMP blocks.
- Hardware register maps: `leon3_irqctrl_regs_map`, `leon3_apbuart_regs_map`, `leon3_gptimerelem_regs_map`, `leon3_gptimer_regs_map`.
- Bus-discovery structs: `amba_device_table`, `amba_apbslv_device_table`, `amba_confarea_type`, `amba_apb_device`, `amba_ahb_device`, and `amba_prom_registers`.
- `_amba_init()` plus externs for discovered global register pointers and platform IDs.
- Vendor/device ID constants for the Gaisler ecosystem.

## Control Flow
Boot-time bus scan code walks AMBA configuration areas using these layout definitions, builds device tables, and then platform code dereferences the exported global register maps for timers, IRQ controllers, and UARTs.

## Dependencies
- Relies on Linux types and OF device-tree integration.
- Closely coupled to LEON platform initialization from `leon.h`.

## Integration Points
LEON bus enumeration, timer setup, interrupt routing, debug UART access, and peripheral driver matching depend on this file’s register and ID definitions.

## Risks
Register-map or vendor-ID mistakes would misidentify on-chip peripherals or program the wrong register block. Several global externs imply a shared mutable platform state that must be initialized in the right order.

## Test/Build Signals
Build signal is successful LEON AMBA platform code compilation. Runtime signals are correct device discovery, timer/IRQ register access, and matching of on-chip Gaisler peripherals.
