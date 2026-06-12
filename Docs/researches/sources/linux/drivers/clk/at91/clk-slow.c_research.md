# Research: sources/linux/drivers/clk/at91/clk-slow.c

## Purpose
This file implements the AT91SAM9260-style slow-clock mux, which reports whether the slow clock currently comes from one of two parents based on the `OSCSEL` status bit.

## Important APIs/Data Structures
- `struct clk_sam9260_slow` stores the PMC regmap.
- `clk_sam9260_slow_get_parent()` is the only behavioral method and reads `AT91_PMC_OSCSEL` from `AT91_PMC_SR`.
- `at91_clk_register_sam9260_slow()` is the constructor.

## Control Flow
- Registration validates that a name and at least one parent array were supplied, allocates the object, and registers a parented mux-style clock.
- `get_parent()` reads `AT91_PMC_SR`; if `OSCSEL` is set it returns parent index 1, otherwise parent index 0.
- There is no local enable, disable, or rate logic because the hardware path is effectively a status-reporting mux in this driver.

## Dependencies
- Linux common clock framework.
- AT91 PMC status register definitions.
- SoC or DT-compat setup code that provides the two slow-clock parent names.

## Integration Points
- Primarily used by the legacy DT compatibility code for old standalone slow-clock nodes.
- Gives higher-level clock topology a consistent `clk_hw` object instead of special-casing the status bit in consumers.

## Risks
- The driver assumes exactly two meaningful parents even though it only checks for a nonzero parent count.
- Because it is read-only, any attempt to model slow-clock switching with this object would be incorrect; it only reports current hardware state.

## Test/Build Signals
- Build signal: successful compile against `AT91_PMC_OSCSEL`.
- Runtime signal: parent index should track the `OSCSEL` bit observed in `AT91_PMC_SR`.
- Integration signal: DT users of the old slow-clock binding should see a stable mux clock object.
- Failure signal: missing parent names or zero parent count abort registration with `-EINVAL`.
