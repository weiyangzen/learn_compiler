# Research: sources/linux/drivers/base/regmap/regmap-raw-ram.c

## Purpose

This file provides a testing-only RAM-backed regmap transport that supports raw byte-stream reads and writes, including gathered writes and no-increment register behavior. It exists to test regmap raw-access paths and endian handling without hardware.

## Important APIs and Data Structures

- Helper: `decode_reg()`
- Raw transport callbacks:
  - `regmap_raw_ram_gather_write()`
  - `regmap_raw_ram_write()`
  - `regmap_raw_ram_read()`
  - `regmap_raw_ram_free_context()`
- Bus descriptor: `regmap_raw_ram`
- Public initializer: `__regmap_init_raw_ram()`

It also depends on fields in `struct regmap_ram_data`, especially:

- `vals`
- `read`
- `written`
- `reg_endian`
- `noinc_reg`

## Control Flow

`__regmap_init_raw_ram()` requires `config->reg_bits == 16` and a nonzero `max_register`. It allocates `read` and `written` arrays, stores the configured register endianness in `data->reg_endian`, and hands the context to `__regmap_init()`.

`decode_reg()` interprets the 16-bit register-selector bytes as big- or little-endian according to `data->reg_endian`.

Raw writes reach `regmap_raw_ram_gather_write()` either directly or via `regmap_raw_ram_write()`. The function validates 2-byte register selectors and even-length value payloads, decodes the target register, and then either:

- copies the whole payload sequentially into the backing array, marking each register as written, or
- for `noinc_reg`, repeatedly writes to the same logical register and records only the final 16-bit element as the hardware-visible value.

Raw reads perform the inverse operation, either copying a sequential register run or replicating the same register contents for no-increment reads.

## Dependencies

- Regmap core raw-access machinery.
- Testing-only `struct regmap_ram_data`.
- Endian conversion helpers from `<linux/swab.h>`.

## Integration Points

- This is the fake hardware backend for the raw-access portions of `regmap-kunit.c`.
- It allows KUnit to verify regmap raw reads, raw writes, no-increment semantics, and endian conversions independently of real buses.

## Risks

- The backend only supports 16-bit register selectors, so it is intentionally narrow.
- Like `regmap-ram.c`, accesses trust higher layers for bounds correctness.
- The initializer has asymmetric allocation cleanup: if `written` allocation fails or `__regmap_init()` returns an error, the already-allocated `read` bookkeeping and context are not cleaned up in this file, making failure-path leaks a maintenance risk.
- Pointer arithmetic and `memcpy()` operate on a `u16` view of `data->vals`, so the caller must supply correctly sized backing storage.

## Test and Build Signals

- Extensively exercised by the raw-access tests in `regmap-kunit.c`, including endian-dependent reads, writes, sync, ranges, and no-increment operations.
- That KUnit coverage is the main validation signal for this backend.
