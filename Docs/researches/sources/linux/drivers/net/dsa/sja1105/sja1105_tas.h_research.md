# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_tas.h

## Purpose

This header declares the SJA1105 TAS interface and state structures used by the core driver, taprio offload path, VL gate path, and PTP notifications. It also provides no-op or `-EOPNOTSUPP` fallbacks when TAS support is not compiled in.

## Important APIs/Data Structures

- `SJA1105_TAS_MAX_DELTA` defines the maximum hardware interval field used by taprio and gate validation.
- `enum sja1105_tas_state` tracks disabled, enabled-not-running, and running scheduler states.
- `enum sja1105_ptp_op` records whether the last PTP event was none, a clock step, or a frequency adjustment.
- `struct sja1105_gate_entry` stores one global VL gate event, linked into `sja1105_gating_config`.
- `struct sja1105_gating_config` stores the global gate cycle time, base time, entry count, and sorted gate-entry list.
- `struct sja1105_tas_data` stores per-port taprio offloads, global gate config, state-machine work item, timing parameters, and enable state.
- Declared APIs include taprio setup, TAS setup/teardown, PTP clockstep/adjfreq notifications, gate conflict checking, and schedule table initialization.

## Control Flow

- With `CONFIG_NET_DSA_SJA1105_TAS` enabled, callers include this header to access concrete TAS state and function declarations implemented in `sja1105_tas.c`.
- Without that config, `struct sja1105_tas_data` is reduced to a dummy byte and public functions either do nothing or reject unsupported offloads.
- VL code uses the gate-list definitions to populate time-triggered VL schedules that TAS later turns into static schedule tables.

## Dependencies

- Includes `<net/pkt_sched.h>` for `struct tc_taprio_qopt_offload`.
- Relies on SJA1105 static config constants, especially `SJA1105_MAX_NUM_PORTS`, via surrounding driver headers.
- Depends on `struct dsa_switch`, `struct netlink_ext_ack`, and forward-declared `struct sja1105_private` from the DSA/SJA1105 environment.

## Integration Points

- Main SJA1105 setup/teardown calls the setup and teardown helpers to initialize and clean TAS state.
- DSA `setup_tc` implementation delegates taprio offload requests to `sja1105_setup_tc_taprio()`.
- PTP code calls the notification helpers after clock changes.
- VL gate setup relies on `sja1105_gating_check_conflicts()` and `sja1105_init_scheduling()` to integrate gate actions with taprio schedules.

## Risks

- The disabled-config inline for `sja1105_gating_check_conflicts()` has a signature mismatch risk relative to the enabled declaration because callers must be compiled consistently with the feature guard.
- Gate entries hold pointers to flow rules, so rule lifetime must outlive schedule rebuilding and conflict checks.
- `SJA1105_TAS_MAX_DELTA` is a hardware limit; callers must convert intervals using the same 200 ns delta base as implementation code.
- `struct sja1105_tas_data` is embedded in private driver state, so changes to it affect all SJA1105 builds.

## Test/Build Signals

- Build signal: both `CONFIG_NET_DSA_SJA1105_TAS=y/m` and disabled configurations should compile.
- API signal: taprio setup should return `-EOPNOTSUPP` when TAS is disabled.
- Runtime signal: initialized TAS state should have an empty gate list, disabled state, and `SJA1105_PTP_NONE` last operation.
- Integration signal: VL gate and taprio code should share the same gate configuration without type or lifetime warnings.

