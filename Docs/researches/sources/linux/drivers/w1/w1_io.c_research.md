# Research: sources/linux/drivers/w1/w1_io.c

## Purpose
`w1_io.c` provides the low-level 1-Wire wire operations used by the w1 core and slave drivers. It implements bit, byte, block, reset, ROM selection, resume, CRC8, search dispatch, and strong-pullup scheduling on top of hardware master callbacks.

## Important APIs/data structures
- Module parameters `delay_coef` and `disable_irqs`: tune bit-bang delay and interrupt masking.
- `w1_touch_bit()`, `w1_triplet()`, `w1_read_8()`, `w1_write_8()`, `w1_read_block()`, `w1_write_block()`, `w1_touch_block()`.
- `w1_reset_bus()`: reset/presence sequence.
- `w1_calc_crc8()`: table-based Dallas CRC8.
- `w1_search_devices()`: invokes hardware search or generic search.
- `w1_reset_select_slave()` and `w1_reset_resume_command()`: ROM selection helpers.
- `w1_next_pullup()`: one-shot strong pullup request.

## Control flow
- Public helpers prefer hardware callbacks when provided by `struct w1_bus_master`; otherwise they synthesize operations from lower-level read/write bit callbacks.
- Bit-banged write and read paths use microsecond delays matching 1-Wire timing, optionally disabling IRQs around critical sections.
- `w1_pre_write()` arms master-provided strong pullup before the final write byte/bit when requested; `w1_post_write()` clears the request or sleeps if hardware pullup is unavailable.
- `w1_reset_select_slave()` resets the bus and sends `SKIP_ROM` for a single registered slave or `MATCH_ROM` for multi-slave buses.
- `w1_reset_resume_command()` resets and sends `RESUME_CMD` or `SKIP_ROM` depending on slave count.

## Dependencies
- Internal w1 declarations from `w1_internal.h`.
- Hardware master callbacks installed by master drivers through `w1_add_master_device()`.
- Kernel delay, interrupt, module parameter, and export APIs.

## Integration points
- Slave drivers use these exported primitives to implement device commands.
- The core search path uses `w1_triplet()` and `w1_search_devices()`.
- Master drivers can provide higher-level callbacks to bypass generic bit-banging.
- Strong pullup requests from drivers such as `w1_therm.c` and `w1_ds28e04.c` flow through `w1_next_pullup()`.

## Risks
- Timing is critical; changing delays, IRQ masking, or pullup placement can break marginal buses.
- `w1_reset_select_slave()` uses `SKIP_ROM` when the core knows only one slave, which some drivers intentionally avoid during discovery-sensitive flows.
- `w1_read_block()` returns `u8`, so lengths above 255 cannot be represented accurately through the generic return type.
- `w1_next_pullup()` only stores a one-shot duration; callers must request it immediately before the write that needs pullup.

## Test/build signals
- Exported GPL symbols include the main wire primitives and ROM selection helpers.
- Runtime signal: master drivers with only bit callbacks can still perform byte/block transactions.
- Module parameters `delay_coef` and `disable_irqs` alter bit-bang behavior.
- CRC8 validation by slave drivers depends on `w1_calc_crc8()` matching Dallas polynomial table behavior.
