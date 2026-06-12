# Research: sources/linux/drivers/clk/bcm/clk-bcm63268-timer.c

## Purpose
This driver provides the BCM63268 timer-related clock gates and reset controls from one register block. It combines a onecell clock provider with a reset controller because the same bitfield governs both enable and reset semantics.

## Important APIs/data structures
- `struct bcm63268_tclkrst_hw`: top-level state containing the mapped register block, spinlock, reset controller, and onecell clock data.
- `struct bcm63268_tclk_table_entry`: maps exported clock names to hardware bits.
- `bcm63268_timer_clocks[]`: the static list of EPHY, GPHY, DSL, wake-on, FAP, UTO, and USB-reference clocks.
- Reset-controller ops `bcm63268_timer_reset_assert()`, `deassert()`, `reset()`, and `status()`.
- `bcm63268_tclk_probe()`: registration path for both subsystems.

## Control flow
Probe scans the clock table to determine the highest bit index, allocates a `clk_hw_onecell_data` sized to that sparse bitmap, maps the MMIO resource, and registers a gate clock for every named entry. It then publishes the onecell provider, initializes the embedded reset controller, and registers it. Reset operations all funnel through `bcm63268_timer_reset_update()`, which flips the bit under a spinlock; the `reset()` path adds required delays both after assert and after deassert so the hardware has time to settle.

## Dependencies
- Common clock framework gate helpers.
- Reset-controller core.
- Platform-driver MMIO mapping.
- DT binding bit indices from `dt-bindings/clock/bcm63268-clock.h`.

## Integration points
- Exports clocks and resets from the same DT node, reflecting the BCM63268 hardware model.
- Uses big-endian gate semantics and active-low reset interpretation encoded directly in the read-modify-write helpers.
- Provides the timer-adjacent reference clocks needed by networking and DSL-related blocks.

## Risks
- The reset bits are inverted relative to asserted state, so misunderstanding the polarity would break both reset status and the helper operations.
- The driver sizes its onecell array to the highest bit, not the number of clocks, so sparse bitmaps must stay consistent with the binding IDs.
- Hardware settling depends on fixed microsecond sleeps; shortening them risks incomplete resets.

## Test/build signals
- Build signal: compilation validates the combination of reset-controller and common-clock APIs.
- Probe signal: the node should produce both a clock provider and a reset controller.
- Functional signal: toggling an exported reset should change the corresponding status bit and clocks should gate through the same register without cross-corruption.
