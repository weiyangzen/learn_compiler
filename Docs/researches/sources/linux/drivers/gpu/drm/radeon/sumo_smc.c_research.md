# Research: sources/linux/drivers/gpu/drm/radeon/sumo_smc.c

## Purpose

`sumo_smc.c` implements Sumo-specific SMU register messaging and firmware coordination helpers. It sends service requests to the SMU, initializes M3 arbiter parameter tables, notifies alternate VDDNB changes, triggers graphics power-gating initialization, configures boost timers and TDP limits, toggles boost state, and reads the running SMU firmware version.

## Important APIs/Data Structures

- `sumo_send_msg_to_smu()` is the local handshake helper that writes `GFX_INT_REQ` with a service index and waits on `GFX_INT_STATUS`/`GFX_INT_REQ` bits.
- Service IDs identify power-gating init, alternate VDDNB notification, and boost/timer service routine 20.
- `sumo_initialize_m3_arb()` writes three groups of M3 arbiter parameters from `sumo_power_info::sys_info` when dynamic M3 arbitration is enabled.
- `sumo_smu_notify_alt_vddnb_change()` writes the `RCU_ALTVDDNB_NOTIFY` parameter and sends the alternate VDDNB service message when supported.
- `sumo_smu_pg_init()`, `sumo_enable_boost_timer()`, `sumo_set_tdp_limit()`, `sumo_boost_state_enable()`, and `sumo_get_running_fw_version()` provide the cross-file SMU services declared in `sumo_dpm.h`.

## Control Flow

SMU messages follow a polling handshake: wait for prior `INT_DONE`, assert `INT_REQ` with the service index, wait for request visibility, wait for `INT_ACK`, wait for `INT_DONE`, then clear `INT_REQ`. Alternate VDDNB notification first checks feature enablement, chip family, and minimum firmware version, then writes a bitfield parameter for power-saving and forced NB PS1 before sending the message.

Boost setup reads the LCLK timer prescaler, computes a period from the XCLK and a power-of-four prescaler, writes the GNB power reporting timer, boost/throttle margins, global and power-gating TDP limits, then sends service routine 20. Per-level TDP limits are packed into one of three RCU registers depending on DPM index.

## Dependencies

The file includes `radeon.h`, `sumod.h`, `sumo_dpm.h`, and `ppsmc.h`. It depends on Radeon MMIO/RCU access macros, `udelay()`, `rdev->usec_timeout`, `radeon_get_xclk()`, Sumo register definitions, and the shared `sumo_power_info` layout.

## Integration Points

- `sumo_dpm_setup_asic()` calls M3 initialization and firmware-version retrieval.
- `sumo_gfx_powergating_initialize()` calls `sumo_smu_pg_init()` during staged power-gating setup.
- `sumo_dpm_enable()` calls `sumo_enable_boost_timer()` when boost is enabled.
- Power-state switching calls alternate VDDNB notifications and boost enable/disable helpers.
- `sumo_program_power_level()` calls `sumo_set_tdp_limit()` when boost support is active.

## Risks

- Poll loops do not return timeout errors, so failed SMU handshakes can be silent until later DPM behavior breaks.
- `sumo_set_tdp_limit()` leaves `regoffset` as zero for unsupported indexes, so callers must pass only supported DPM indexes.
- Alternate VDDNB depends on firmware version `>= 0x00010C00`; using it before `fw_version` is populated or on unsupported families is intentionally suppressed.
- Boost timer math depends on XCLK and prescaler interpretation; wrong units would misprogram GNB power reporting.

## Test/Build Signals

- Compile coverage validates the Sumo register macros and shared DPM prototypes.
- Runtime signals include the firmware version log, successful power-gating initialization, boost state changes, alternate VDDNB behavior, and stable DPM transitions.
- SMU interrupt handshake failures, missing boost behavior, or incorrect NB voltage transitions are the main behavioral signals for this file.
