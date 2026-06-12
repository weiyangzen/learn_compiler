# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc.h

## Purpose

`dc.h` is the primary public Display Core interface. It defines DC versioning, capability/configuration/debug structures, plane and color-management objects, link and sink objects, validation/commit contracts, display link APIs, power and DMUB integration points, diagnostics, and software-state snapshots used by register programming.

## Important APIs/Data Structures

- Global constants include `DC_VER`, `MAX_SURFACES`, `MAX_PLANES`, `MAX_STREAMS`, eDP/DPIA limits, and fast-flip transition defaults.
- Capability structures include `dc_plane_cap`, `dc_color_caps`, `dc_dmub_caps`, `dc_scl_caps`, `dc_caps`, and `dc_cap_funcs`.
- Configuration and debug structures include `dc_config`, `dc_bug_wa`, `dc_debug_options`, `dc_check_config`, `dc_current_properties`, `dc_bounding_box_overrides`, and `dc_qos_info`.
- Clock, memory, and VM structures include `dc_clocks`, `dc_phy_addr_space_config`, `dc_virtual_addr_space_config`, `dchub_init_data`, and bandwidth validation trace macros.
- Plane/color structures include `dc_hdr_static_metadata`, `dc_transfer_func`, `dc_3dlut`, `dc_3dlut_dma`, `dc_plane_cm`, `dc_plane_status`, `surface_update_flags`, `dc_plane_state`, `dc_plane_info`, `dc_fast_update`, and `dc_surface_update`.
- Core topology structures include `dc_link`, `dc_sink`, `dc`, `dc_validation_set`, `dc_scaling_info`, `dc_underflow_debug_data`, `power_features`, and `dc_register_software_state`.
- Public APIs cover DC creation/destruction, VM setup, plane object lifetime, validation, stream commit, link detection/training/control, DDC/AUX, backlight, PSR/Replay, USB4 DPIA bandwidth, sink lifetime, interrupts, power, HDCP, clocks, idle optimizations, DMUB async operations, diagnostics, DSC, accelerated-mode disable, and underflow/power-feature reporting.

## Control Flow

This header declares interfaces rather than implementing them, but it establishes the main DC lifecycle. Callers create a `struct dc` with `dc_create()` and `dc_init_data`, initialize hardware with `dc_hardware_init()`, validate proposed stream/plane sets with `dc_validate_*()`, and commit active streams with `dc_commit_streams()`. Runtime updates use `dc_surface_update`, `dc_fast_update`, `surface_update_flags`, and stream update structures to describe whether a change is fast, medium, or full.

Link flow starts from stable boot-time `dc_link` objects accessed by `dc_get_link_at_index()`. Callers detect connection state, add or remove remote MST sinks, read or write I2C/AUX, choose or override DP link settings, handle HPD IRQ/link loss/test automation, and control panel features such as backlight, PSR, Replay, ALPM, and USB4 bandwidth.

Power and firmware flow is exposed through `dc_set_power_state()`, idle optimization wrappers, DMUB notification and async command helpers, memory clock lock/unlock APIs, and hardware release/resume functions. Many macros and wrappers route caller information into internal implementations, for example `dc_allow_idle_optimizations()` and `dc_exit_ips_for_hw_access()`.

## Dependencies

- Includes foundational DC and kernel/display headers: `dc_types.h`, `dc_state.h`, `dc_plane.h`, graphics object definitions, logger/HDCP/GPIO/link-service types, OPP/compressor/DMCU/HWSS types, DML and DML2 wrappers, DMUB command definitions, SSPL types, `dc_stream.h`, and `dc_dsc.h`.
- References many forward-declared hardware and firmware structures such as DMCUB notifications, register-state dumps, pipe contexts, resource pools, link services, and underflow debug blocks.
- Public APIs depend on the broader AMD display stack for implementations in core, link, resource, color, DMUB, and hardware-sequencer modules.

## Integration Points

`dc.h` is the integration surface between Display Manager and Display Core. Display Manager uses it to instantiate DC, enumerate links and sinks, validate atomic state, commit display modes, submit flips and color updates, process hotplug/HPD IRQ events, perform AUX/I2C transactions, control panel power/backlight/PSR/Replay, and query diagnostics.

Within DC, the same structures coordinate resource validation, DML bandwidth calculations, HWSS programming, color module decisions, DMUB firmware commands, power optimization, and link training. `struct dc` is the central runtime object tying together debug/config flags, capabilities, current state, resource pool, clock manager, HW sequencer, DML contexts, firmware services, scratch memory, and VM helper state.

## Risks

- The header is very broad; changes to common structures such as `dc_plane_state`, `dc_link`, `dc_sink`, or `dc_debug_options` can have large cross-module blast radius.
- Many APIs accept raw pointers and rely on caller serialization, object lifetime discipline, and matching retain/release semantics.
- Numerous bitfields and unions are internal contracts; careless layout or semantic changes can break firmware command packing, debug flags, or register-state tracking.
- `dc_plane_state` embeds large color-management objects and also holds pointers such as `gamcor_tf`; raw copying must preserve ownership rules.
- Debug/config fields can override core policy, power behavior, link training, bandwidth validation, and firmware features, so tests need to cover both default and overridden paths.
- Public declarations for link, power, DMUB, and validation behavior span multiple implementation files; signature changes require coordinated updates across the display stack.

## Test/Build Signals

The strongest build signal is full AMD display compilation, since this header is included by most DC modules and many DM-facing paths. Focused validation should cover DC create/destroy, VM setup, plane/color object lifetime, validation and commit flows, link detection and HPD IRQ handling, AUX/I2C transfers, DP link training overrides, PSR/Replay/backlight operations, idle power transitions, DMUB command paths, and underflow diagnostics. ABI-style checks should monitor structure layout assumptions for firmware command payloads and register software-state snapshots.
