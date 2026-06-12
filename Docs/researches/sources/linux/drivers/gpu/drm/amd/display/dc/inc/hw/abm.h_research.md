# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/abm.h

## Purpose
`abm.h` defines the Adaptive Backlight Management hardware abstraction. It exposes operations to initialize ABM, set ABM/backlight levels, bind ABM to display pipes/panels, pause/resume behavior, and save/restore state.

## Important APIs/data structures
`struct abm` stores the DC context, function table, and a `dmcu_is_running` flag. `struct abm_funcs` declares callbacks for `abm_init`, `set_abm_level`, immediate disable, pipe binding, PWM backlight programming, current/target backlight reads, firmware/config initialization, pause control, save/restore, and extended pipe binding with OTG/power-sequence instances.

`struct abm_save_restore` is forward-declared for opaque state transfer.

## Control flow
Display code initializes ABM with backlight/user levels, associates ABM with the active controller or OTG/panel, programs PWM backlight levels, optionally loads ABM firmware/config data, and controls pause or disable during transitions. Save/restore supports power-management or panel-state transitions.

## Dependencies
The header includes `dm_services_types.h` and relies on `dc_context` and basic kernel integer/boolean types from that environment.

## Integration points
`resource_pool` holds ABM instances, and `stream_resource` can reference an ABM for a stream. HWSS uses ABM callbacks for backlight and ABM level operations during pipe and stream programming.

## Risks
Panel instance, OTG instance, controller ID, and power-sequence instance must be matched correctly. Backlight PWM uses unsigned 16.16 fixed-point encoding, so callers must scale values consistently. Firmware/DMCU running state can gate support.

## Test/build signals
Build signals are concrete ABM implementation vtables. Runtime signals include correct panel backlight ramping, ABM level changes, pause/disable behavior, resume restore, and no regressions when multiple panels or multiple ABM instances are present.
