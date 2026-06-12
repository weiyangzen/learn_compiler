# Research: sources/linux/drivers/clk/keystone/sci-clk.c

## Purpose
This file implements the TI SCI clock provider, which exposes firmware-managed clocks through the Linux common clock framework. Instead of programming local registers, it translates prepare, rate, and parent operations into TI SCI protocol calls handled by system firmware.

## Important APIs and data structures
- `struct sci_clk_provider` stores the TI SCI handle, clock ops table, device, and the discovered clock list.
- `struct sci_clk` stores the framework handle plus `dev_id`, `clk_id`, parent count, optional flags, and a small determine-rate cache.
- `sci_clk_ops` implements prepare/unprepare, rate queries, best-rate selection, set-rate, and parent get/set through `ti_sci_clk_ops`.
- Discovery helpers: `_sci_clk_build()`, `ti_sci_scan_clocks_from_fw()`, `ti_sci_scan_clocks_from_dt()`, and `sci_clk_get()`.
- `ti_sci_clk_probe()` is the platform-driver entry point.

## Control flow
- Probe acquires the TI SCI handle, allocates a provider, then discovers clocks either from firmware (`CONFIG_TI_SCI_CLK_PROBE_FROM_FW`) or by scanning DT clock references that point back to this provider.
- Discovery creates `struct sci_clk` records, sorts and de-duplicates them, then `_sci_clk_build()` registers each one as a `clk_hw`.
- The provider is exported through `of_clk_add_hw_provider()` with `sci_clk_get()` translating `<dev_id, clk_id>` phandle arguments.
- Runtime operations are thin firmware RPC wrappers: prepare/unprepare map to `get_clock`/`put_clock`, `determine_rate` calls `get_best_match_freq`, and parent changes offset the requested index to the SCI firmware clock numbering scheme.

## Dependencies
- Common clock framework, platform-driver infrastructure, and OF APIs.
- TI SCI protocol support from `linux/soc/ti/ti_sci_protocol.h`.
- Optional list sorting and binary search utilities for clock discovery/indexing.

## Integration points
- Compatible string: `ti,k2g-sci-clk`.
- Requires `#clock-cells = <2>` semantics because clocks are identified by device ID and clock ID.
- Integrates tightly with DT-assigned clocks and parent lists when using the DT scan mode.

## Risks
- The DT scan path intentionally infers the provider’s reachable clocks from references found elsewhere in the tree, so unused clocks are invisible unless firmware scan mode is enabled.
- The discovery and parent-numbering model assumes SCI clock IDs for parents are contiguous after the child clock; if firmware conventions change, mux behavior would break.
- Errors often surface only as runtime firmware failures, not local register-state diagnostics, which can complicate debugging.

## Test/build signals
- Build signal is successful linkage against `TI_SCI_PROTOCOL`.
- Runtime signal is successful provider registration, correct response to `clk_get()` phandle lookups, and working prepare/rate/parent operations through firmware.
- Useful validation includes assigned-clocks handling, mux parent selection, and comparing `recalc_rate()` against firmware-reported values before and after rate changes.
