# Research: sources/linux/drivers/clk/stm32/reset-stm32.h

## Purpose
This header defines the lightweight reset-description contract shared between STM32 RCC drivers and the generic reset backend in `reset-stm32.c`.

## Important APIs/data structures
- `struct stm32_reset_cfg`: per-reset-line description containing register offset, bit index, and whether the hardware uses separate set/clear addresses.
- `struct clk_stm32_reset_data`: SoC-level reset-provider descriptor passed into `stm32_rcc_reset_init`; includes an optional explicit reset-line table, number of resets, and global clear-register offset.
- `stm32_rcc_reset_init(struct device *dev, struct clk_stm32_reset_data *data, void __iomem *base)`: public initializer used by RCC drivers.

## Control flow
The header contains no executable logic, but it defines two operating modes for the reset backend. If `reset_lines` is NULL, `reset-stm32.c` derives offsets and bits algorithmically from reset ids and uses `clear_offset` to decide whether deassert writes go to a separate clear register. If `reset_lines` is non-NULL, SoC drivers provide exact per-reset metadata and `nr_lines` becomes the authoritative reset namespace size.

## Dependencies
- Relies on Linux scalar types such as `u16`, `u8`, `u32`, and `bool`, plus reset framework types referenced by pointer.
- Included by `clk-stm32-core.c`, `clk-stm32mp1.c`, `clk-stm32mp13.c`, `clk-stm32mp21.c`, `clk-stm32mp25.c`, and `reset-stm32.c`.

## Integration points
- MP1 uses this contract with only `nr_lines` and `clear_offset`, relying on implicit id-to-bank decoding.
- MP13 similarly provides count plus clear offset.
- MP21 and MP25 populate explicit `reset_lines` arrays, allowing non-uniform offsets and per-line set/clear semantics.
- `stm32_rcc_match_data` in `clk-stm32-core.h` carries a `reset_data` pointer of this type.

## Risks
- The `ops` field in `struct clk_stm32_reset_data` is present but unused by `reset-stm32.c` in this subset, which can mislead maintainers into expecting pluggable reset ops.
- `nr_lines` meaning differs slightly between implicit and explicit-table modes: it acts as a namespace limit in both cases, but only explicit mode guarantees every id has a table entry.
- Because the header has no include guards visible in this excerpt, correctness relies on surrounding inclusion patterns or compiler behavior elsewhere in the file tree.

## Test/build signals
- This header is validated mainly through compilation of the RCC and reset source files that include it.
- Runtime coverage is indirect: successful reset registration and reset consumer behavior confirm the structures were populated correctly.
- The unused `ops` member is a maintenance smell rather than a build issue; ordinary builds will not catch misunderstandings around it.
