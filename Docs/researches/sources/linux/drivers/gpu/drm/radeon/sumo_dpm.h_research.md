# Research: sources/linux/drivers/gpu/drm/radeon/sumo_dpm.h

## Purpose

`sumo_dpm.h` is the shared Sumo DPM interface and data model. It defines Sumo power-level/state structures, BIOS-derived system information, runtime power-management private state, default DPM tuning constants, and cross-file prototypes implemented by `sumo_dpm.c` and `sumo_smc.c`.

## Important APIs/Data Structures

- `struct sumo_pl` describes one hardware power level: SCLK, VDDC index, deep-sleep and self-sleep divider indexes, GNB slow permission, and SCLK DPM TDP limit.
- `struct sumo_ps` contains up to `SUMO_MAX_HARDWARE_POWERLEVELS` levels, a level count, and flags for force NB PS1 and boost state.
- Mapping table structures represent display-clock voltage limits, 2-bit to 7-bit VID mappings, and SCLK-to-voltage mappings.
- `struct sumo_sys_info` stores BIOS/platform data including boot/min clocks, boot UMA clock, boot NB voltage, HTC thermal limits, voltage mappings, M3 arbiter parameter sets, boost margins, TDP limits, boost SCLK/VID, and boost enablement.
- `struct sumo_power_info` is the runtime private state: timing parameters, thermal limits, firmware version, system info, boot/ACPI/boost levels, feature flags, and current/requested Radeon and Sumo power states.
- Prototypes expose DPM helpers such as clock-gating init, VC/SSTP programming, SMU control, mapping-table builders, VID conversion, sleep-divider helpers, and SMC helpers for M3 arbitration, power gating, boost, TDP, alternate VDDNB, and firmware version.

## Control Flow

The header has no runtime flow, but it defines the state carried through the Sumo DPM lifecycle. `sumo_dpm_init()` fills `sumo_sys_info`, boot/ACPI states, per-PowerPlay `sumo_ps` records, and feature flags. Enable and transition paths mutate `current_*`, `requested_*`, and `boost_pl` fields. `sumo_smc.c` reads the same `sumo_power_info` data to program firmware-facing registers for M3 arbitration, boost, TDP, and alternate VDDNB.

## Dependencies

The file includes `atom.h` for ATOM BIOS table types and `radeon.h` for `struct radeon_device`, `struct radeon_ps`, and Radeon PM definitions. Its prototypes depend on implementations in `sumo_dpm.c` and `sumo_smc.c`, and its constants align with register fields in `sumod.h`.

## Integration Points

- `sumo_dpm.c` owns most structure population and DPM state transitions using these types.
- `sumo_smc.c` consumes `sumo_power_info` and `sumo_sys_info` for SMU register programming.
- Radeon PM core stores `struct sumo_power_info` at `rdev->pm.dpm.priv` and `struct sumo_ps` at each `radeon_ps::ps_priv`.
- ATOM BIOS parsing fills the mapping tables and system-info fields declared here.

## Risks

- The fixed maximum of five Sumo hardware levels must be respected by BIOS parsing and state construction.
- `sumo_power_info` stores shallow copies of `radeon_ps` with `ps_priv` repointed to embedded `sumo_ps`; incorrect copying can leave dangling private pointers.
- VID mapping tables have only four entries, so callers must validate BIOS voltage indexes.
- Feature flags strongly affect register programming paths; inconsistent defaults can leave DPM, deep sleep, power gating, or boost half-configured.

## Test/Build Signals

- Compile coverage catches signature mismatches between the header and `sumo_dpm.c`/`sumo_smc.c`.
- Runtime signals include successful Sumo DPM init, parsed power-state printing, boost enablement, current clock/voltage queries, and SMU firmware-version reporting.
- Allocation, BIOS parsing, or feature-flag errors surface through DPM init failures or missing/incorrect state-transition behavior.
