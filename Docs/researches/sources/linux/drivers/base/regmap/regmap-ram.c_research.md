# Research: sources/linux/drivers/base/regmap/regmap-ram.c

## Purpose

This file provides a simple in-memory regmap transport intended for testing. It behaves like a register array with bookkeeping bits that record which registers were read or written.

## Important APIs and Data Structures

- `struct regmap_ram_data` is defined in shared regmap internals and is the backend context used here.
- Accessors:
  - `regmap_ram_write()`
  - `regmap_ram_read()`
  - `regmap_ram_free_context()`
- Bus descriptor: `regmap_ram`
- Public initializer: `__regmap_init_ram()`

The backend relies on `data->vals`, `data->read`, and `data->written`.

## Control Flow

`__regmap_init_ram()` validates that `config->max_register` is nonzero, allocates `read` and `written` boolean arrays sized to `max_register + 1`, then calls `__regmap_init()` with a bus that exposes `reg_read`, `reg_write`, `fast_io`, and a custom context-free callback.

Read and write callbacks simply index directly into `data->vals[reg]`, update the corresponding bookkeeping array, and return success. `regmap_ram_free_context()` frees the backing arrays and the context struct when the regmap is destroyed.

## Dependencies

- Regmap core for all formatting, caching, and lifecycle integration.
- The testing-oriented `struct regmap_ram_data` contract from `internal.h`.
- Basic memory-allocation helpers.

## Integration Points

- Used heavily by `regmap-kunit.c` to emulate hardware without transport dependencies.
- Useful for unit tests or synthetic regmap instances that need deterministic bookkeeping of direct hardware touches.

## Risks

- This backend trusts the regmap core to keep register indices in range; the accessors themselves do not bounds-check.
- Ownership is split: the caller supplies `struct regmap_ram_data`, but this backend frees it in `free_context`, so callers must allocate it in a way that matches that lifetime.
- It is explicitly marked as testing-only and should not be mistaken for a production transport.

## Test and Build Signals

- Strongly exercised by `regmap-kunit.c`, which uses this backend for most cache and access-policy tests.
- Small implementation surface means regressions are usually exposed through the broader KUnit suite.
