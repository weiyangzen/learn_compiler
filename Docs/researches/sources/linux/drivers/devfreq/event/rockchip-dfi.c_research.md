# Research: sources/linux/drivers/devfreq/event/rockchip-dfi.c

## Purpose
`rockchip-dfi.c` implements a Rockchip DDR monitor provider for two consumers at once: the devfreq-event framework and, when enabled, the perf PMU subsystem. It measures per-channel DRAM traffic and cycles, adapts to multiple Rockchip SoCs, and exposes busy-channel summaries for devfreq-based memory scaling.

## Important APIs/data structures
- `struct rockchip_dfi`: central state with MMIO base, PMU regmap, optional clock, channel topology, last event/perf counters, mutex, seqlock, perf PMU state, and device descriptor.
- `struct dmc_count` / `struct dmc_count_channel`: per-channel snapshots of access and cycle counters.
- Devfreq event hooks:
  - `rockchip_dfi_event_enable()`
  - `rockchip_dfi_event_disable()`
  - `rockchip_dfi_get_event()`
- SoC setup callbacks selected by OF match:
  - `rk3399_dfi_init()`
  - `rk3568_dfi_init()`
  - `rk3588_dfi_init()`
- Optional perf integration:
  - PMU attribute groups
  - `rockchip_ddr_perf_init()`
  - hrtimer-based aggregation and CPU hotplug migration

## Control flow
- Probe resolves SoC-specific init via `of_device_get_match_data()`, maps the DDR monitor registers, reads PMU syscon state, fills the event descriptor, and registers a devfreq event device.
- `rockchip_dfi_enable()` reference-counts users, enables the monitor clock once, derives the correct DDRMON control word from the DDR type, and starts software monitoring for each active channel.
- `rockchip_dfi_get_event()` snapshots counters, compares them with `last_event_count`, selects the busiest enabled channel, and reports:
  - `load_count = access_delta * 4`
  - `total_count = clock_cycle_delta`
- `rockchip_dfi_disable()` decrements `usecount`, disables monitor bits on the last user, and ungates the clock.
- If `CONFIG_PERF_EVENTS` is enabled, the same hardware is also exported as `rockchip_ddr` PMU with synthetic byte and cycle events aggregated by an hrtimer.

## Dependencies
- Devfreq event core, platform/OF plumbing, regmap syscon, Rockchip PMUGRF headers, perf PMU infrastructure, hrtimer, CPU hotplug, and clk APIs.

## Integration points
- Consumed by Rockchip DMC devfreq drivers through the devfreq-event API.
- Exposes perf events and sysfs PMU attributes under the perf subsystem when configured.
- OF-compatible strings bind different SoC topology decoders.

## Risks
- One hardware block serves both devfreq and perf users; the internal `usecount`, `active_events`, and counter baselines must stay coherent or counts drift.
- The event path reports only the busiest channel to devfreq, which simplifies scaling decisions but can hide distributed multi-channel load.
- DDR type decoding and channel-width extraction depend on SoC-specific PMUGRF fields; incorrect firmware/syscon data breaks interpretation.

## Test/build signals
- Built via `CONFIG_DEVFREQ_EVENT_ROCKCHIP_DFI`.
- Runtime signals include a registered devfreq-event device and, with perf enabled, a `rockchip_ddr` PMU exposing cycle/byte events.
- SoC-specific init functions and OF matches indicate expected validation on RK3399, RK3568, and RK3588 hardware descriptions.
