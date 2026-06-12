# Research: sources/linux/include/linux/soc/ti/omap1-io.h

## Purpose
Provides legacy OMAP1 physical register addresses and optional raw read/write helper declarations for older platform code.

## Important APIs/Data Structures
With `CONFIG_ARCH_OMAP1`, `omap_readb/w/l()` and `omap_writeb/w/l()` access physical addresses; compile-test stubs return zero or no-op. Register macros cover system control, ULPD, clock generator, DPLL, DSP clock control, PWL, and pin multiplexing registers.

## Control Flow
Legacy code reads or writes fixed physical addresses to configure clocks, USB, DSP, pinmux, and low-power state. The header notes ioremap plus raw access should be preferred where possible.

## Dependencies
Depends on OMAP1 architecture support or compile-test stubs, Linux integer types, and fixed SoC physical address maps.

## Integration Points
OMAP1 clock, mux, USB, PM, and board code use these constants for low-level register access.

## Risks
Direct physical-address access is fragile and bypasses modern resource management. Compile-test stubs can mask missing runtime support. Wrong writes can break clocks or pinmux globally.

## Test/Build Signals
Build signals include OMAP1 and compile-test configurations. Runtime signals include expected clock/ULPD/pinmux effects and no users relying on stub values on real hardware.
