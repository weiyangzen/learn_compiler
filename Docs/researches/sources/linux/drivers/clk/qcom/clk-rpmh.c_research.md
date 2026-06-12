# Research: sources/linux/drivers/clk/qcom/clk-rpmh.c

## Purpose
This file implements the Qualcomm RPMh clock provider used on newer SoCs where clock votes are expressed through RPMh ARC, VRM, and BCM resources described in command DB. It exposes fixed-divide XO-style clocks, RF/LN_BB/CLKA rails, and BCM-managed functional clocks across many Qualcomm platforms.

## Important APIs/data structures
- `struct clk_rpmh`: per-clock object with resource name, divider, resolved RPMh address, on-value, current state, aggregated state, last-sent state, unit scaling, device pointer, and peer pointer.
- `struct bcm_db`: command DB auxiliary payload format used to derive BCM vote units.
- `struct clk_rpmh_desc`: SoC descriptor with a `clk_hw` table, count, and `clka_optional` policy.
- `clk_rpmh_send_aggregate_command()`: central state machine for ARC/VRM resources across sleep, wake, and active-only states.
- `clk_rpmh_aggregate_state_send_command()`: updates local and peer state masks before sending the aggregated vote.
- `clk_rpmh_bcm_send_cmd()` and `clk_rpmh_bcm_set_rate()`: BCM-specific vote path using `BCM_TCS_CMD`.
- `cmd_db_read_addr()` and `cmd_db_read_aux_data()`: lookup hooks used during probe to resolve RPMh resources and scaling units.
- `rpmh_write()` / `rpmh_write_async()`: transport APIs for synchronous and asynchronous TCS commands.

## Control flow
- Macro families define large sets of static clock objects for ARC, VRM, and BCM resources, typically in peer pairs where the `_ao` clock only votes wake and active-only states.
- Probe enters `clk_rpmh_probe()`, selects the matching `clk_rpmh_desc`, then iterates every declared clock.
- For each clock, probe resolves the RPMh base address from command DB, optionally skips missing `clka*` resources when `clka_optional` is true, reads BCM aux data when available, computes `unit` in Hz, stores the resolved device pointer, and registers the clock.
- After all clock registrations succeed, probe publishes the OF provider.
- ARC/VRM `prepare` sets the clock’s local state mask, ORs it with the peer’s state, then sends only the states whose aggregated bits changed.
- `unprepare` clears the local mask and re-sends the reduced aggregate.
- `recalc_rate` is fixed as `parent_rate / div` for ARC/VRM clocks.
- BCM clocks interpret `rate / unit` as a vote magnitude, clamp it to `BCM_TCS_CMD_VOTE_MASK`, and only emit an active-only RPMh command.

## Dependencies
- Linux common clock framework and platform driver infrastructure.
- Qualcomm RPMh stack: `soc/qcom/rpmh.h`, `soc/qcom/tcs.h`, and command DB support from `soc/qcom/cmd-db.h`.
- DT binding clock IDs from `dt-bindings/clock/qcom,rpmh.h`.
- Kernel string helpers for warning text and standard locking via the global `rpmh_clk_lock`.

## Integration points
- Command DB is the decisive integration point: the resource names embedded in static definitions must match firmware-provided RPMh resource entries.
- Device tree compatible strings pick one SoC descriptor and therefore one subset of the large static clock inventory.
- Common clock consumers get these clocks through the OF provider; BCM users can request rates while ARC/VRM users mostly request enable state and inherit a divided parent rate.
- Optional `clka` handling explicitly supports platforms where some downstream-described resources are missing from command DB.

## Risks
- Resource-name mismatches with command DB cause probe failure unless explicitly treated as optional.
- State aggregation spans peer clocks; stale `peer->state` or incorrect `valid_state_mask` values would produce wrong RPMh votes.
- BCM clocks depend on aux data width/unit conventions from firmware; malformed aux data would distort rate-to-vote conversion.
- The implementation caches `last_sent_aggr_state`; out-of-band firmware changes are invisible and could leave Linux believing no update is needed.
- Some platform descriptors intentionally omit resources due to missing or unconnected hardware, which makes maintenance sensitive to DT binding drift.

## Test/build signals
- Build-time signal: the file registers a platform driver with `core_initcall(clk_rpmh_init)` and depends on RPMh, TCS, and command DB headers.
- Runtime signal: probe emits explicit errors for missing resource addresses, aux-data failures, and per-clock registration failures; successful completion emits `Registered RPMh clocks` at debug level.
- No dedicated tests are embedded here; practical validation is successful command DB resolution, clock-provider registration, and correct RPMh command emission when consumers prepare or rate-program these clocks.
