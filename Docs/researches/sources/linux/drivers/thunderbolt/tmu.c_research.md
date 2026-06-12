# Research: sources/linux/drivers/thunderbolt/tmu.c

## Purpose

`tmu.c` implements Thunderbolt/USB4 Time Management Unit support. It discovers TMU capabilities, records the current TMU mode, posts grandmaster time to downstream routers, configures requested synchronization modes, and enables or disables TMU hardware across upstream/downstream lane adapters.

## Important APIs/Data Structures

- Mode tables: `tmu_rates[]` maps `enum tb_switch_tmu_mode` to timestamp intervals, and `tmu_params[]` stores frequency windows, averaging constants, replacement timeout/threshold, repetition count, and direction-switch values per mode.
- Public APIs: `tb_switch_tmu_init()`, `tb_switch_tmu_post_time()`, `tb_switch_tmu_disable()`, `tb_switch_tmu_enable()`, and `tb_switch_tmu_configure()`.
- Switch state: `sw->tmu.cap`, `sw->tmu.mode`, `sw->tmu.mode_request`, and `sw->tmu.has_ucap` track capability offset, active mode, requested mode, and uni-directional support.
- Port state: `port->cap_tmu` stores adapter TMU capability offsets discovered through `tb_port_find_cap()`.
- Register helpers: `tb_switch_set_tmu_mode_params()`, `tb_switch_tmu_rate_read()`, `tb_switch_tmu_rate_write()`, `tb_port_tmu_write()`, `tb_port_tmu_rate_write()`, `tb_port_tmu_time_sync_*()`, `tb_port_tmu_unidirectional_*()`, and `tb_port_tmu_enhanced_enable()` read/modify/write TMU router and adapter registers.

## Control Flow

Initialization starts in `tb_switch_tmu_init()`. ICM switches are skipped, the switch TMU capability and each port TIME1 capability are discovered, and `tmu_mode_init()` reads hardware state to infer whether the router is off, LowRes uni-directional, HiFi uni-directional, HiFi bi-directional, or enhanced MedRes uni-directional. The inferred mode becomes both current mode and initial request.

`tb_switch_tmu_configure()` validates a requested mode without immediately touching hardware. It rejects uni-directional modes when UCAP is absent and enhanced mode unless both parent and child support the enhanced TMU path. On success it updates `mode_request`.

`tb_switch_tmu_enable()` sets the time-disruption bit, handles Titan Ridge objection bits for uni-directional modes, and either programs only the host router rate or configures a downstream router. Off-to-mode transitions dispatch to `tb_switch_tmu_enable_unidirectional()`, `tb_switch_tmu_enable_bidirectional()`, or `tb_switch_tmu_enable_enhanced()`. Non-off changes among supported legacy modes go through `tb_switch_tmu_change_mode()`. Failure paths try to restore off or previous mode state.

`tb_switch_tmu_disable()` turns off the rate, disables time sync on the relevant lane adapters, clears uni-directional or enhanced settings where needed, and records `TB_SWITCH_TMU_MODE_OFF`. `tb_switch_tmu_post_time()` reads grandmaster local time from the root router, writes post-local-time registers on a USB4 downstream router, toggles time-disruption, and polls until post-time convergence completes.

## Dependencies

- Includes `<linux/delay.h>` and local `tb.h`.
- Uses Thunderbolt/USB4 register constants such as `TMU_RTR_CS_*`, `TMU_ADP_CS_*`, `TB_TIME_VSEC_3_CS_*`, and field masks.
- Depends on core switch/port helpers: `tb_sw_read()`, `tb_sw_write()`, `tb_port_read()`, `tb_port_write()`, `tb_switch_find_cap()`, `tb_port_find_cap()`, `tb_switch_for_each_port`, `tb_route()`, `tb_upstream_port()`, `tb_switch_downstream_port()`, `tb_switch_parent()`, `tb_switch_is_usb4()`, `tb_switch_is_icm()`, `tb_switch_is_titan_ridge()`, and `usb4_switch_version()`.
- Uses kernel bitfield helpers (`FIELD_PREP`) and delay/polling helpers (`usleep_range`).

## Integration Points

- Switch bring-up calls `tb_switch_tmu_init()` before any other TMU operation so capability offsets and mode state are valid.
- Connection management can call `tb_switch_tmu_configure()` followed by `tb_switch_tmu_enable()` to request a specific time sync mode.
- Hotplug or teardown paths can call `tb_switch_tmu_disable()` to quiesce hardware before removing or reconfiguring a router.
- `tb_switch_tmu_post_time()` integrates a new USB4 router into the existing root-switch grandmaster timebase.
- The code coordinates parent and child routers: uni-directional modes program parent router rates and both sides' lane adapters, while enhanced mode programs per-adapter enhanced registers.

## Risks

- Register programming order matters. Several enable paths rely on a precise sequence across parent/child routers and upstream/downstream adapters; reordered writes can leave TMU half-enabled.
- Error recovery is best-effort and intentionally ignores some follow-up failures. Hardware can remain partially configured if multiple register accesses fail.
- `tb_switch_tmu_enable()` always clears time-disruption at the end and returns that write result, which can mask the original enable error if the final clear fails or succeeds differently.
- Enhanced mode support is inferred from USB4 switch version greater than 1; hardware quirks outside that rule would need explicit handling elsewhere.
- Time posting uses a fixed retry count and short sleep range; slow or wedged hardware returns `-ETIMEDOUT`.

## Test/Build Signals

- Build success requires all TMU register masks and `struct tb_switch`/`struct tb_port` TMU fields to match `tb.h` definitions.
- Useful runtime signals are debug logs such as current mode, requested mode changes, successful mode set, local time posting, and warnings from failed enable attempts.
- There are no direct KUnit cases in this file, so validation depends on Thunderbolt switch bring-up, suspend/resume/hotplug paths, and hardware or integration tests that exercise mode transitions.
