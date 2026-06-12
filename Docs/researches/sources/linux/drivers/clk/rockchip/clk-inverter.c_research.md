# Research: sources/linux/drivers/clk/rockchip/clk-inverter.c

## Purpose

This file implements a Rockchip clock inverter, represented to the common clock framework as a phase-adjustable clock that can switch only between 0 and 180 degrees.

## Important APIs/Data Structures

- `struct rockchip_inv_clock` stores the `clk_hw`, target register, bit shift, flag word, and optional lock.
- `rockchip_inv_get_phase()` reads one hardware bit and maps it to either `0` or `180` degrees.
- `rockchip_inv_set_phase()` validates that only multiples of 180 degrees are requested, then programs the register either with hiword-mask writes or a locked read-modify-write sequence.
- `rockchip_clk_register_inverter()` is the public constructor.

## Control Flow

- Registration allocates `rockchip_inv_clock`, sets `CLK_SET_RATE_PARENT`, wires in the parent list, and registers the clock with CCF.
- Reading phase simply checks the configured bit and returns 180 when set, otherwise 0.
- Setting phase rejects anything that is not an exact multiple of 180 degrees, normalizes the value to one bit, and writes the register using the selected write mode.

## Dependencies

- Common clock framework phase callbacks.
- Raw MMIO register access and optional spinlock serialization.
- Rockchip-local flag definitions from `clk.h`.

## Integration Points

- SoC-specific Rockchip drivers use this helper when a clock path exposes a single inversion bit rather than an arbitrary phase delay circuit.
- The clock advertises itself through the generic CCF phase API, so consumers can call `clk_set_phase()` or `clk_get_phase()` without knowing the Rockchip-specific hardware encoding.

## Risks

- The implementation supports only 0 and 180 degrees. Any consumer expecting finer-grained phase control will get `-EINVAL`.
- In the non-hiword path the code assumes a valid lock pointer when it performs read-modify-write access. A caller that passes no lock for a shared register risks register corruption under concurrency.
- The bit write path uses `reg |= val` after clearing only `BIT(shift)`, so it assumes `val` is already normalized to bit 0 and `shift` is encoded entirely by the previous clear/write placement.

## Test/Build Signals

- Build signal: this file is linked into the common Rockchip clock object and depends only on standard CCF/MMIO support.
- Functional signal: `get_phase()` should return 0 or 180 in direct correspondence with the configured inversion bit.
- API signal: invalid phase requests such as 90 degrees should fail deterministically with `-EINVAL`.
- Integration signal: hiword-mask capable platforms should update the inverter bit with a single write, while older paths should succeed under the provided spinlock.
