# Research: sources/linux/drivers/clk/ux500/clk-prcc.c

## Purpose
This file implements PRCC peripheral and kernel clocks for Ux500 by wrapping PRCC enable/disable registers in common clock framework `clk_ops`.

## Important APIs/Data Structures
- `struct clk_prcc` stores the `clk_hw`, remapped base, bit selector, and cached enable state.
- `clk_prcc_pclk_enable()/disable()` drive `PRCC_PCKEN`, `PRCC_PCKDIS`, and poll `PRCC_PCKSR`.
- `clk_prcc_kclk_enable()/disable()` do the same for kernel clocks via `PRCC_KCKEN`, `PRCC_KCKDIS`, and `PRCC_KCKSR`.
- `clk_reg_prcc_pclk()` and `clk_reg_prcc_kclk()` are exported constructors declared in `clk.h`.

## Control Flow
- A caller passes a physical PRCC block base and one bit mask.
- `clk_reg_prcc()` allocates state, maps a 4 KiB window with `ioremap()`, builds a `clk_init_data`, and registers the clock.
- Enable paths write the relevant set register and spin until hardware reports the bit as active.
- Disable paths only write the disable register and clear the cached `is_enabled` flag.

## Dependencies
- Depends on common clock framework registration, MMIO accessors, and the local helper declarations in `clk.h`.

## Integration Points
- `u8500_of_clk.c` is the primary consumer; it instantiates many PRCC clocks using these helpers.
- Resulting clocks become DT-provided periph or kernel clocks for downstream device drivers.

## Risks
- Enable loops have no timeout, so broken hardware or clock domain issues can hang the caller indefinitely.
- `is_enabled` is software-cached and initialized to `1`, which may diverge from hardware state after boot or firmware setup.
- Failure paths always return `-ENOMEM` after registration failure, even when the actual error was different.

## Test/Build Signals
- Build success requires MMIO and common clock framework headers.
- Runtime signal is successful registration plus peripherals being able to enable/disable their PRCC clocks without hanging.
