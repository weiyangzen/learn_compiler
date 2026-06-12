# Research: sources/linux/drivers/clk/mmp/clk-pxa1908-apbc.c

## Purpose
- Implements the platform driver for the PXA1908 APBC clock block, covering APB-side peripheral gates and a small set of mux clocks.

## Important APIs/Data Structures
- `struct pxa1908_clk_unit` wraps the shared MMP onecell provider and APBC MMIO base.
- `apbc_gate_clks[]` and `apbc_mux_clks[]` describe TWSI, GPIO, KPC, RTC, PWM, UART, thermal, IPC, and SSP clocks.
- `pxa1908_apb_periph_clk_init()` also creates two shared PWM clocks and a dedicated APBC-style `swjtag` clock.

## Control Flow
- Probe allocates state, maps APBC resources, initializes the onecell provider, and registers clocks.
- Shared PWM source gates are registered first so individual PWM leaf gates can depend on them.
- UART and SSP clocks are exposed as mux-plus-gate chains; RTC and KPC use the MMP delayed-gate flag.

## Dependencies
- Uses `dt-bindings/clock/marvell,pxa1908.h` and shared MMP registration helpers from `clk.h`.

## Integration Points
- Bound by `module_platform_driver()` to `marvell,pxa1908-apbc`.
- Exposes APBC clock IDs to DT consumers via `mmp_clk_init()`.

## Risks
- Several helper-registered clocks such as the PWM share gates are not inserted into the unit table, so only named lookup exposes them.
- The APBC register model is encoded entirely in static descriptors, making parent or mask mistakes hard to detect statically.

## Test/Build Signals
- Build signal: loadable platform driver with OF match table.
- Runtime signal: probe fails cleanly on allocation or MMIO mapping errors; shared helpers log per-clock registration failures.
