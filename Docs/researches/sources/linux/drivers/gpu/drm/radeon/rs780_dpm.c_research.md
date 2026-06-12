# Research: sources/linux/drivers/gpu/drm/radeon/rs780_dpm.c

## Purpose
`rs780_dpm.c` implements dynamic power management for RS780/RS880 integrated Radeon GPUs. It parses BIOS PowerPlay and integrated-system tables, initializes DPM engine and voltage/clock throttle registers, switches requested power states, controls UVD clocks around SCLK transitions, reports current performance levels, and supports forced high/low/auto performance levels.

## Important APIs/Data Structures
Public functions include `rs780_dpm_enable`, `rs780_dpm_disable`, `rs780_dpm_set_power_state`, `rs780_dpm_setup_asic`, `rs780_dpm_display_configuration_changed`, `rs780_dpm_init`, `rs780_dpm_print_power_state`, `rs780_dpm_fini`, `rs780_dpm_get_sclk`, `rs780_dpm_get_mclk`, `rs780_dpm_debugfs_print_current_performance_level`, `rs780_dpm_get_current_sclk`, `rs780_dpm_get_current_mclk`, and `rs780_dpm_force_performance_level`. Private accessors `rs780_get_ps` and `rs780_get_pi` unwrap `struct igp_ps` and `struct igp_power_info`. Local unions map AtomBIOS integrated-system, PowerPlay, PPLIB clock, and power-state table revisions.

## Control Flow
`rs780_dpm_init` allocates `igp_power_info`, obtains platform caps, parses the PowerPlay table into `radeon_ps` entries with `igp_ps` private state, then parses IntegratedSystemInfo for voltage PWM and UMA clock data. Enabling DPM records active CRTC/refresh mode, disables VBIOS power saving, initializes R600-style DPM parameters and the boot SCLK entry, starts dynamic PM with SPLL bypass toggles, presets feedback divider ranges, initializes voltage scaling when available, programs clock scaling/transition counters, adaptive throttle timing, and optional graphics clock gating. A state switch forces max voltage, programs compatible min/max feedback dividers, selects vblank source, enables engine clock scaling, re-enables voltage scaling, and updates UVD clocks before or after SCLK changes depending on direction.

## Dependencies
This file includes Linux PCI and seq_file headers plus `atom.h`, `r600_dpm.h`, `radeon.h`, `radeon_asic.h`, `rs780_dpm.h`, and `rs780d.h`. It depends on R600 DPM register helper functions, AtomBIOS clock-divider and table parsing, DRM CRTC mode helpers, Radeon IRQ and vblank helpers, UVD clock control, fixed Radeon DPM state structures, and RS780 register/default macros.

## Integration Points
The file is the DPM backend for RS780/RS880 ASIC callbacks. `rs690.c` consults `radeon_dpm_get_sclk` for RS780/RS880 display watermark low/high calculations, which can reach `rs780_dpm_get_sclk`. Debugfs and sysfs-style DPM reporting paths use the print/current-level helpers. Display reconfiguration calls `rs780_dpm_display_configuration_changed` to refresh throttle timing based on CRTC refresh rate. Thermal IRQ disable in `rs780_dpm_disable` integrates with the common Radeon IRQ path.

## Risks
PowerPlay parsing assumes table offsets and sizes are valid once the AtomBIOS header parses; malformed BIOS data can lead to failed init or partially allocated state. `rs780_set_engine_clock_scaling` rejects transitions if min/max/current dividers have incompatible ref/post dividers, so some BIOS states may be unusable. Voltage control is disabled if BIOS PWM fields are inconsistent, but wrong values that pass validation can still cause unstable voltage programming. Forced performance changes disable scaling and must restore voltage/clock scaling correctly for auto mode. Current SCLK is inferred from feedback-divider status and PLL fields, so bad masks or PLL state can misreport performance.

## Test/Build Signals
Build signals include successful compilation with R600 DPM helpers and AtomBIOS structs. Runtime signals include `rs780_dpm_init` finding valid IntegratedSystemInfo and PowerPlay tables, DPM enable not seeing preexisting dynamic PM, stable state transitions under workload, correct UVD playback clocks, no voltage-related hangs, useful debugfs current-performance output, and display mode changes updating target/count registers without underruns.
