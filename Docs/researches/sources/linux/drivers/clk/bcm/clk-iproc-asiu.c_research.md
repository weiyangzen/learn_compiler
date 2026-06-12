# Research: sources/linux/drivers/clk/bcm/clk-iproc-asiu.c

## Purpose
This file implements the shared iProc ASIU clock provider. It handles a small bank of clocks whose rates are set by per-clock high and low divisors plus optional gate bits.

## Important APIs/data structures
- `struct iproc_asiu_clk`: one exported ASIU clock, containing its `clk_hw`, divider descriptor, gate descriptor, back-pointer to the parent `iproc_asiu`, and cached rate.
- `struct iproc_asiu`: top-level container with divider and gate MMIO bases, onecell clock storage, and the array of per-clock objects.
- Clock ops `iproc_asiu_clk_enable()`, `disable()`, `recalc_rate()`, `determine_rate()`, and `set_rate()`.
- `iproc_asiu_setup()`: shared helper that maps resources, registers each named clock, and publishes a onecell provider.

## Control flow
The shared setup helper validates descriptor inputs, allocates the onecell container and clock array, maps separate divider and gate resources, then iterates `clock-output-names` from DT to create one `clk_hw` per ASIU output. Runtime gating simply toggles the configured enable bit unless the descriptor marks the clock as always-on. Rate calculation checks whether the divider is enabled; if not, it returns the parent rate, otherwise it reconstructs the effective divisor from the high and low halves. Rate determination chooses the nearest integer division of the parent, and `set_rate()` either disables the divider when the requested rate equals the parent or programs symmetric high and low divider halves to approximate the requested output.

## Dependencies
- Common clock framework `clk_hw` APIs.
- Early OF MMIO mapping and onecell provider registration.
- Descriptor types and declarations from `clk-iproc.h`.
- Correct `clock-output-names` population in DT.

## Integration points
- Used by SoC descriptor files such as `clk-cygnus.c`, which provide the divider and gate tables.
- Exposes a onecell provider whose clock ordering follows the descriptor arrays and the DT output-name ordering.
- Separates gate and divider resources, matching the split ASIU register model.

## Risks
- The driver assumes a specific symmetric divider-programming scheme, so hardware variants with different divider semantics would need a different helper.
- Error unwinding spans dynamically allocated arrays and two MMIO mappings, making cleanup correctness important.
- Always-on clocks are encoded as invalid gate offsets, which is compact but easy to misuse in descriptor tables.

## Test/build signals
- Build signal: successful compilation validates the shared helper against common-clock and iProc descriptor APIs.
- Boot signal: a matching SoC descriptor should be able to publish its ASIU onecell provider via this helper.
- Functional signal: enabling gates and changing rates should produce parent bypass when requested and divider-based outputs when the divisor is active.
