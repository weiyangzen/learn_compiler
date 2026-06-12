# Research: sources/linux/drivers/clk/tegra/clk-bpmp.c

## Purpose
Bridges the Linux clock framework to Tegra BPMP firmware-managed clocks. Instead of touching registers locally, this file discovers clocks through the BPMP ABI, registers matching `clk_hw` objects, and forwards rate, parent, and enable operations through message-based RPC.

## Important APIs/data structures
- `struct tegra_bpmp_clk_info`: firmware-discovered metadata including BPMP clock ID, name, parent IDs, and capability flags.
- `struct tegra_bpmp_clk`: registered `clk_hw` plus BPMP handle and parent-ID map.
- `struct tegra_bpmp_clk_message`: generic message wrapper for BPMP clock RPCs.
- Core helpers:
  - `tegra_bpmp_clk_transfer()`
  - `tegra_bpmp_clk_get_max_id()`
  - `tegra_bpmp_clk_get_info()`
  - `tegra_bpmp_clk_register()`
  - `tegra_bpmp_register_clocks()`
  - `tegra_bpmp_init_clocks()`

## Control flow
Initialization begins in `tegra_bpmp_init_clocks()`, which asks firmware for the max clock ID, probes each ID with `CMD_CLK_GET_ALL_INFO`, filters holes, then recursively registers clocks in parent-before-child order. Each registered clock picks a `clk_ops` table based on BPMP capability and permission flags: gate-only, mux, rate-changeable, read-only, or combined variants. Runtime CCF operations such as prepare, unprepare, get/set parent, determine/set rate, and recalc rate all marshal BPMP ABI request/response structs through `tegra_bpmp_clk_transfer()`. Finally, the file publishes an OF clock provider that translates DT phandles containing BPMP clock IDs back to registered `clk_hw` instances.

## Dependencies
- BPMP core and ABI headers from `soc/tegra/bpmp*.h`.
- CCF APIs and OF `of_clk_add_hw_provider()`.
- Dynamic memory for clock metadata and parent maps.

## Integration points
- Consumed by BPMP-enabled Tegra platforms when `CLK_TEGRA_BPMP` is built.
- Uses firmware clock IDs from DT phandles, not Linux-local enum IDs.
- Depends on the enclosing `struct tegra_bpmp` to provide storage for `clocks` and `num_clocks`.

## Risks
- Firmware is authoritative; ABI mismatches or inconsistent permission bits can break clock registration or produce degraded read-only fallbacks.
- The file deliberately stores error pointers in `bpmp->clocks[]` to avoid retrying failed registrations, which simplifies recursion but can complicate later teardown assumptions.
- `tegra_bpmp_unregister_clocks()` blindly dereferences entries and assumes successful registrations, so it relies on caller context and initialization discipline.

## Test/build signals
- Built only when `CONFIG_CLK_TEGRA_BPMP` is enabled.
- Runtime success signals include nonzero probed clock count, successful provider registration, and working BPMP-mediated enable/rate operations.
- No selftests; firmware RPC success and clock-tree visibility are the practical checks.
