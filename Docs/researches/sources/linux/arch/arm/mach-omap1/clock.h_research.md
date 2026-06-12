# Research: sources/linux/arch/arm/mach-omap1/clock.h

## Purpose
Private OMAP1 clock header that defines the clock object model, platform flags, helper structures, CKCTL bit positions, and the function prototypes used by `clock.c` and `clock_data.c`.

## Important APIs/Data Structures
- `struct omap1_clk`: wraps `clk_hw` plus OMAP1-specific register, rate, and callback metadata.
- `struct clkops`: hardware enable/disable callbacks distinct from CCF `clk_ops`.
- Helper wrappers `struct uart_clk` and `struct arm_idlect1_clk`.
- CPU capability flags `CK_310`, `CK_7XX`, `CK_1510`, `CK_16XX`, and `CK_1710`.

## Control Flow
- No executable logic beyond `to_omap1_clk()`; this file defines how runtime code interprets clocks.

## Dependencies
- Depends on Linux clk/clkdev/clk-provider headers.
- Shared by `clock.c`, `clock_data.c`, and `opp_data.c`.

## Integration Points
- The bit offsets here are consumed by clock definitions to map software concepts onto `ARM_CKCTL`, `ARM_IDLECT2`, `DSP_IDLECT2`, and related OMAP registers.
- Prototypes expose the full set of rate and gate helpers that concrete clock descriptions bind into each `struct omap1_clk`.

## Risks
- This header encodes many hardware bit positions; stale values would systematically break multiple clocks rather than a single device.
- There are two operation layers (`clkops` and CCF `clk_ops`), which is flexible but easy to misunderstand when extending the subsystem.

## Test/Build Signals
- Build signal is successful compilation of all OMAP1 clock sources and consumers.
- Runtime validation is indirect through correct rate, gate, and idle-control behavior of the clocks built from these definitions.
