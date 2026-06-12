# Research: sources/linux/drivers/clk/at91/clk-main.c

## Purpose
This file implements the AT91 main clock family: the external main oscillator, the internal RC oscillator, the legacy RM9200 main clock, and the newer SAM9x5 main clock mux that switches between RC and crystal sources while probing the effective main frequency.

## Important APIs/Data Structures
- `struct clk_main_osc`, `struct clk_main_rc_osc`, `struct clk_rm9200_main`, and `struct clk_sam9x5_main` each model a different hardware flavor.
- `clk_main_probe_frequency()` and `clk_main_recalc_rate()` encapsulate the `MCFR` frequency-measurement logic, including timeout and sleep behavior.
- `clk_main_parent_select()` and the `MOR_KEY_MASK` handling are central to safe parent switching on SAM9x5-class hardware.
- Four public constructors expose the supported clock types: `at91_clk_register_main_osc()`, `at91_clk_register_main_rc_osc()`, `at91_clk_register_rm9200_main()`, and `at91_clk_register_sam9x5_main()`.

## Control Flow
- The external oscillator path toggles `MOSCEN`, honors `OSCBYPASS`, waits for `MOSCS`, and saves/restores only readiness state.
- The RC oscillator path toggles `MOSCRCEN`, reports fixed frequency/accuracy metadata, and also restores only enabled state.
- Frequency probing loops on `AT91_CKGR_MCFR` until `MAINRDY` is asserted, using `udelay()` during very early boot and `usleep_range()` once the kernel is running normally.
- Legacy RM9200 main clocks are passive wrappers around that probe/recalc logic, while SAM9x5 main clocks additionally switch the `MOSCSEL` parent bit in `MOR` and wait for `MOSCSELS`.
- Save/restore behavior varies: RC and external oscillators preserve enable state, while SAM9x5 main preserves selected parent plus readiness assumptions.

## Dependencies
- Linux common clock framework and delay APIs.
- PMC register definitions for `MOR`, `MCFR`, status bits, and clock selection.
- Regmap access to the PMC syscon.
- SoC setup files across this directory that choose which main-clock flavor to instantiate.

## Integration Points
- Nearly every SoC setup file in this directory builds its clock tree on top of one or more constructors from this file.
- The main clock output is the parent for PLLs, UTMI, and master clocks, so frequency-probe correctness has system-wide impact.
- The legacy DT compatibility layer also instantiates these clocks directly for old-style clock nodes.
- Suspend/resume context restoration in the wider PMC subsystem depends on these clocks preserving oscillator readiness and mux state accurately.

## Risks
- The driver relies on measured `MCFR` values when no explicit parent frequency is known; if the measurement is unavailable it falls back to warnings and approximate behavior.
- Parent switching on SAM9x5 writes a keyed register (`MOR`), so accidental bit clobbering would disrupt oscillator configuration beyond simple mux selection.
- The save-context path for `clk_sam9x5_main` stores readiness based on `clk_main_rc_osc_is_prepared(&clkmain->hw)`, which is subtle because the object is not actually a `clk_main_rc_osc`.
- Early-boot polling loops are foundational for the rest of the PMC tree, so timing regressions here affect every downstream clock registration.

## Test/Build Signals
- Build signal: all four constructors and their `clk_ops` must compile against the AT91 PMC register definitions.
- Boot signal: `mainck` creation should succeed for both legacy RM9200-style and SAM9x5-style topologies before PLL registration begins.
- Runtime signal: switching `mainck` parents on SAM9x5 should update `MOSCSEL`, wait for `MOSCSELS`, and leave `recalc_rate()` consistent with `MCFR`.
- Failure signal: frequency-probe timeout returns `-ETIMEDOUT`, and unsupported oscillator conditions block higher-level clock setup.
