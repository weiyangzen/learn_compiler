# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/pll.c

## Purpose
This file implements the shared DSS PLL registry, enable/disable/config wrappers, Type-A and Type-B PLL clock calculations, and low-level PLL register programming/wait routines.

## Important APIs/Data Structures
Key public APIs include `dss_pll_register()`, `dss_pll_unregister()`, `dss_pll_find()`, `dss_pll_find_by_src()`, `dss_pll_get_clkout_idx_for_src()`, `dss_pll_enable()`, `dss_pll_disable()`, `dss_pll_set_config()`, `dss_pll_hsdiv_calc_a()`, `dss_pll_calc_a()`, `dss_pll_calc_b()`, `dss_pll_wait_reset_done()`, `dss_pll_write_config_type_a()`, and `dss_pll_write_config_type_b()`. Important data structures are `struct dss_pll`, `struct dss_pll_hw`, `struct dss_pll_clock_info`, and `struct dss_pll_ops`.

## Control Flow
PLL registration stores a PLL in the first empty DSS PLL slot. Enable prepares the input clock, enables an optional regulator, and invokes hardware-specific ops; disable reverses that and clears cached clock info. Type-A calculation iterates reference divisors and multipliers within hardware limits, optionally in reverse order for errata i886, and calls a callback for each candidate. Type-B calculation directly derives N, M, fractional M, M2, sigma-delta, DCO, and clkout for a target output. Type-A programming writes M/N/HSDIV fields, handles frequency selectors and errata i932 lock retry behavior, enables HSDIV outputs, and waits for acknowledgements. Type-B programming writes M/N/fractional/M2 fields and waits for GO clear and PLL lock.

## Dependencies
It depends on Linux clocks, regulators, delays, scheduler timeouts, MMIO helpers, and local `dss.h` field macros and PLL type definitions. HDMI PLL and video PLL adapters call into this file through the shared framework.

## Integration Points
`hdmi_pll.c` uses Type-B programming and `dss_pll_calc_b()` for HDMI clocks. `video-pll.c` uses Type-A programming for DRA7 video PLLs. Display clock selection code can find PLLs by DSS clock source and determine output divisor index.

## Risks
PLL programming is hardware-critical and timeout-sensitive. Off-by-one register fields differ between Type-A and Type-B PLLs. Errata handling changes iteration order and lock behavior. `dss_pll_calc_a()` loops use `n != n_stop` and `m != m_stop`, so endpoint inclusion semantics are subtle. Incorrect clock calculations can cause display instability or failed lock.

## Test/Build Signals
Build signals are successful compilation with HDMI/video PLL users. Runtime signals include PLL reset done, GO bit clearing, lock status, HSDIV acknowledgement, correct pixel clocks, and absence of timeout/error logs during display enable.
