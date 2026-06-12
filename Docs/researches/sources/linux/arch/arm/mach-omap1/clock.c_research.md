# Research: sources/linux/arch/arm/mach-omap1/clock.c

## Purpose
Core OMAP1 clock-framework implementation. It provides rate recalculation, rate selection, gate/ungate behavior, DSP-domain handling, UART clock special cases, and common-clock-framework (`clk_hw`) operations used by the OMAP1 clock inventory.

## Important APIs/Data Structures
- Global clock anchors `api_ck_p`, `ck_dpll1_p`, and `ck_ref_p`.
- `struct clkops` implementations: `clkops_generic`, `clkops_dspck`, and `clkops_uart_16xx`.
- Common clock ops tables: `omap1_clk_gate_ops`, `omap1_clk_rate_ops`, `omap1_clk_full_ops`, and `omap1_clk_null_ops`.
- Rate helpers such as `omap1_select_table_rate()`, `omap1_clk_set_rate_ckctl_arm()`, `omap1_set_uart_rate()`, and `propagate_rate()`.

## Control Flow
- Clock enable/disable paths examine `enable_reg` and take the matching spinlock before manipulating hardware bits.
- Rate determination routes through per-clock callbacks when present, otherwise falls back to static or parent-derived rates.
- DSP-domain clocks temporarily enable `api_ck` so register accesses are legal, then restore prior state.
- `propagate_rate()` forces recursive recalc through CCF by calling `clk_get_rate()` on a named clock subtree root.

## Dependencies
- Depends on `clock.h` for the OMAP1 clock object model, `opp.h` for table-based MPU rates, and `hardware.h`/`iomap.h` for raw register access.
- Uses Linux CCF and clkdev infrastructure heavily.

## Integration Points
- The functions here are consumed by the concrete clock definitions in `clock_data.c`.
- Shared OMAP1 bring-up calls `omap1_clk_init()` and `omap1_clk_late_init()` from the broader machine init path.
- Exported behavior shapes UART, DSP, USB, LCD, and MPU clock handling for the rest of the platform.

## Risks
- Register locking is split by register family; assigning a clock the wrong `enable_reg` would create data races or incorrect serialization.
- Some comments explicitly mark misuse of `enable_bit` and UART SYSC handling as architectural debt.
- Table-based rate selection and CCF rate propagation assume the OPP table and clock inventory stay synchronized.

## Test/Build Signals
- Build signals are successful registration of OMAP1 clock providers and the absence of unresolved CCF callbacks.
- Runtime signals include stable parent/child rates, working UART/DSP clocks, and no warnings from `propagate_rate()` or unsupported rate transitions.
