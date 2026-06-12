# Research: sources/linux/include/linux/clk/imx.h

## Purpose
This header exposes a narrow i.MX clock hook for wait-clock handling on i.MX6SL.

## Important APIs/Data Structures
The only declaration is `imx6sl_set_wait_clk(bool enter)`, used to indicate entry to or exit from a wait-clock state.

## Control Flow
Platform power or idle code calls the function with `enter` true before entering the relevant wait mode and false when leaving it. The implementation adjusts clock behavior for that low-power transition.

## Dependencies
The header depends on `bool` and platform support from i.MX clock code. It contains no fallback stub, so callers must be built only when the implementation is available.

## Integration Points
It links i.MX power-management paths to the clock controller code for i.MX6SL-specific wait-mode handling.

## Risks
Calling it on unsupported SoCs or in the wrong transition order can leave clocks in a low-power configuration. Missing implementation causes link failures.

## Test/Build Signals
Build signal is resolution of `imx6sl_set_wait_clk`. Runtime signals are successful suspend/idle entry and resume with expected clocks restored.
