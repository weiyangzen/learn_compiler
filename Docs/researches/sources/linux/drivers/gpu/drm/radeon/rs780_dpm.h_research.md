# Research: sources/linux/drivers/gpu/drm/radeon/rs780_dpm.h

## Purpose
`rs780_dpm.h` defines the RS780/RS880 integrated-GPU DPM private data model and default throttle/voltage constants used by `rs780_dpm.c`. It describes voltage levels, per-device power-management metadata, per-power-state clock/voltage metadata, and hardware default values for feedback-dividers, PWM timing, clock-gating, and UVD defaults.

## Important APIs/Data Structures
`enum rs780_vddc_level` defines unknown, low, and high voltage selectors used in parsed PPLIB states. `struct igp_power_info` stores BIOS-derived flags and values such as PWM inversion, PWM voltage control, voltage-control availability, graphics clock-gating enable, system config, boot UMA clock, voltage limits, boot/intermediate voltages, PWM period, active CRTC, and refresh rate. `struct igp_ps` stores per-state min/max VDDC level, low/high SCLK, and flags. Constants such as `RS780_CGFTV_DFLT`, `RS780_FVTHROTUTC*_DFLT`, `RS780_FVTHROTPWM*`, `RS780D_*`, `RS880D_*`, `RS780_SLOWCLKFEEDBACKDIV_DFLT`, `RS780_CGCLKGATING_DFLT`, `RS780_DEFAULT_VCLK_FREQ`, and `RS780_DEFAULT_DCLK_FREQ` provide register programming defaults.

## Control Flow
There is no executable control flow. `rs780_dpm.c` allocates `igp_power_info`, attaches `igp_ps` to each `radeon_ps`, fills these structures from AtomBIOS tables, then programs RS780 throttle/PWM registers using the defaults and BIOS fields defined here.

## Dependencies
The header does not include other files but relies on kernel/Radeon code having already defined `bool`, `u16`, and `u32`. It is tightly coupled to AtomBIOS table interpretation in `rs780_dpm.c` and to RS780 register macros in `rs780d.h`.

## Integration Points
This header is consumed by the RS780 DPM backend and indirectly by any Radeon PM code that calls that backend. The default UVD frequencies are used when BIOS UVD states omit VCLK/DCLK. The voltage and feedback-div range constants are selected by device IDs for RS780D and RS880D variants during voltage-scaling initialization.

## Risks
The default constants directly affect voltage and frequency transition timing; wrong defaults can create instability or excessive power use. `RS880D_FVTHROTPWMFBDIVRANGEREG2_DFLT` uses mixed-case hex spelling (`0xBa`), which is valid C but visually easy to misread. The structs are private contracts between BIOS parsing and register programming; changing field units or interpretation would break DPM behavior.

## Test/Build Signals
Compile coverage comes from `rs780_dpm.c`. Runtime validation is indirect: DPM init should populate sane `igp_power_info` and `igp_ps` values, printed power states should show expected low/high SCLK and voltage indices, UVD defaults should appear only when BIOS values are missing, and voltage/clock transitions should remain stable.
