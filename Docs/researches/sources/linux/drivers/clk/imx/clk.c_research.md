# Research: sources/linux/drivers/clk/imx/clk.c

## Purpose
This file provides shared i.MX clock infrastructure helpers used by many SoC-specific clock drivers. It exports the global CCM spinlock, helper routines for fixed-clock acquisition and registration checking, a small MMDC handshake utility, a CSCMR1 fixup helper, and optional early-console UART clock retention logic for built-in kernels.

## Important APIs and data structures
- `DEFINE_SPINLOCK(imx_ccm_lock)` is the shared lock used by many helper constructors in `clk.h`.
- `imx_unregister_hw_clocks()` and `imx_check_clk_hws()` support bulk cleanup and diagnostics for arrays of `clk_hw`.
- `imx_obtain_fixed_clock()`, `imx_obtain_fixed_clock_hw()`, and `imx_obtain_fixed_of_clock()` resolve DT-provided fixed clocks or synthesize fallback fixed-rate clocks.
- `imx_get_clk_hw_by_name()` wraps `of_clk_get_by_name()` and returns `clk_hw`.
- `imx_mmdc_mask_handshake()` updates the CCM handshake bits for MMDC channels.
- `imx_cscmr1_fixup()` encodes the non-linear VF-series divider field mapping.

## Control flow
- Most functions are small synchronous helpers called by SoC clock init code.
- Fixed-clock acquisition first probes `/clocks/<name>` via `imx_obtain_fixed_clock_from_dt()`, then falls back to `imx_clk_fixed()`.
- In non-module builds, early boot parameters `earlycon` and `earlyprintk` set `imx_keep_uart_clocks`; later `imx_register_uart_clocks()` walks stdout clock parents and enables them so the boot console survives clock-tree bring-up.
- A late initcall path disables and releases those retained UART clocks once the system no longer needs them.

## Dependencies
- OF path lookup and provider APIs.
- Linux common clock framework and `__clk_get_hw()`.
- Shared i.MX helper constructors declared in `clk.h`.
- Built-in-kernel-only setup parameter and initcall infrastructure for UART clock retention.

## Integration points
- Exported GPL symbols are consumed by many `drivers/clk/imx/clk-*.c` files.
- The fixed-clock helpers bridge DT clock nodes and synthetic fallback clocks, which is important for backward-compatible board descriptions.
- UART retention logic depends on `of_stdout` and only matters when the clock driver is built into the kernel.

## Risks
- `imx_check_clocks()` and `imx_check_clk_hws()` only log failures; callers must still avoid dereferencing bad entries.
- The `/clocks/<name>` lookup convention is helpful but brittle if DT layout conventions change.
- Early UART retention intentionally keeps clocks enabled across initialization, so misuse could mask unused-clock problems.

## Test/build signals
- Build signal is widespread link success for exported helpers and the shared `imx_ccm_lock`.
- Runtime signal is correct fallback behavior when fixed clocks are missing from DT and clean early-console preservation when `earlycon` or `earlyprintk` is used.
- There are no selftests in this file; failures surface as boot-time clock registration errors or console loss.
