# Research: sources/linux/drivers/gpu/drm/sti/sti_dvo.c

## Purpose
`sti_dvo.c` implements the digital video output bridge and LVDS connector path. It programs DVO formatter registers, generates AWG sync microcode for panel timings, manages DVO clocks, obtains panel modes, and attaches to the TVOUT-created LVDS encoder.

## Important APIs/Data Structures
`struct dvo_config` defines byte LUT ordering, flags, and AWG generator callback. `struct sti_dvo` stores bridge state, clocks, registers, panel, mode, config, and encoder. `struct sti_dvo_connector` wraps a DRM connector. Bridge funcs are `sti_dvo_pre_enable()`, `sti_dvo_disable()`, and `sti_dvo_set_mode()`.

## Control Flow
Probe allocates a DRM bridge object, maps `dvo-reg`, gets pixel/core clocks plus optional main/aux parents, records a panel phandle, and adds a component. Bind finds the LVDS encoder, adds/attaches the bridge, creates an LVDS connector, installs helper funcs, and attaches it to the encoder. Mode set copies the mode, chooses clock parents based on main/aux mixer path, sets DVO clock rates, and selects 24-bit RGB data-enable config. Pre-enable clears old config, generates/programs AWG instructions, enables clocks and panel, writes LUTs, and enables the formatter. Disable reverses formatter/AWG, panel, and clocks.

## Dependencies
The file uses DRM bridge/connector/panel helpers, Linux component/clock/OF/platform APIs, local AWG utilities, and mixer path information from `to_sti_mixer()`.

## Integration Points
TVOUT creates the LVDS encoder and configures VIP routing; this file attaches the DVO bridge/connector to that encoder. Panel modes come from `drm_panel_get_modes()`.

## Risks
The probe stores and then releases `panel_node`; connector detect later uses that saved pointer, so lifetime assumptions are delicate. Only one DVO config is currently supported. Clock-rate validation uses a tight 50 Hz tolerance.

## Test/Build Signals
Build signals require `sti_awg_utils` and DRM bridge/panel APIs. Runtime signals include LVDS connector detection, panel mode enumeration, AWG debugfs microcode, successful clock parent/rate changes, and panel enable/disable calls.
