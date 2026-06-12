# Research: sources/linux/arch/mips/kernel/cps-vec-ns16550.S

## Purpose
Provides tiny early-debug serial output routines for MIPS CPS exception vectors using an NS16550-compatible UART, allowing BEV exception dumps before the normal console stack is available.

## Important APIs/Data Structures
Important entry points are `_mips_cps_putc`, `_mips_cps_puts`, `_mips_cps_putx4`, `_mips_cps_putx8`, `_mips_cps_putx16`, `_mips_cps_putx32`, `_mips_cps_putx64`, and `mips_cps_bev_dump`.

## Control Flow
The low-level printer spins on the UART line-status register until the transmitter is ready, emits characters, and composes helper routines for strings and hexadecimal values. `mips_cps_bev_dump` formats a compact exception dump by printing labels and selected CP0 register contents through those primitives.

## Dependencies
Depends on serial register offsets, CPS assembly support, UART MMIO base conventions established by configuration, and exception-vector code that calls the dump routine.

## Integration Points
Integrated only when `CONFIG_MIPS_CPS_NS16550` is enabled, where CPS BEV vectors use it to produce very early crash diagnostics.

## Risks
Early debug output must not assume a working kernel environment. Incorrect UART offsets or shifts can hang exception vectors while trying to print diagnostics, making failures harder rather than easier to debug.

## Test/Build Signals
Build signal is successful assembly under CPS/NS16550 configs. Runtime evidence is visible BEV exception output on the configured serial port during early failures.
