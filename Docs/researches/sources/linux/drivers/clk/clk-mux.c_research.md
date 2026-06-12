# Research: sources/linux/drivers/clk/clk-mux.c

## Purpose
Implements the common clock framework's generic multiplexer clock helper. It provides parent-index translation, parent switching, read-only mux support, and registration/devm wrappers for MMIO-backed mux clocks.

## Important APIs/data structures
- `struct clk_mux`: framework-owned mux descriptor.
- Exported helpers:
  `clk_mux_val_to_index()` and `clk_mux_index_to_val()`.
- `clk_mux_ops` and `clk_mux_ro_ops`.
- Registration APIs:
  `__clk_hw_register_mux()`, `__devm_clk_hw_register_mux()`, `clk_register_mux_table()`, and unregister helpers.

## Control flow
- `clk_mux_val_to_index()` translates register contents into a parent index, honoring lookup tables or index-bit/index-one encodings.
- `clk_mux_index_to_val()` performs the inverse translation for register writes.
- `clk_mux_get_parent()` reads the register field and maps it to a parent index.
- `clk_mux_set_parent()` optionally takes a lock, uses hiword-mask mode when requested or read-modify-write otherwise, inserts the translated mux value, and writes the result back.
- `clk_mux_determine_rate()` delegates to `clk_mux_determine_rate_flags()` using the mux's flags.
- Registration validates hiword-mask geometry, allocates the mux object, fills `clk_init_data` with names, parent arrays, and the correct ops set, then registers through device or DT APIs.

## Dependencies
- Common clock framework.
- MMIO accessors with optional big-endian handling.
- Optional spinlock protection and devres for managed cleanup.

## Integration points
- This is a reusable CCF primitive used by SoC-specific clock drivers.
- Supports parent representation by name, parent_data, or direct parent_hw pointers.
- Read-only mux ops let providers surface strap-selected parents without writable hardware control.

## Risks
- Incorrect `mask`, `shift`, or table encoding will route clocks to the wrong parent.
- Hiword-mask mode is limited to low-word fields and rejects invalid geometries.
- Like the gate helper, safe concurrent use depends on callers providing locking for shared registers.

## Test/build signals
- Exported GPL symbols and standard helper coverage through downstream users.
- No dedicated tests are present in this subset.
