# Research: sources/linux/drivers/gpu/drm/radeon/sumo_dpm.c

## Purpose

`sumo_dpm.c` implements dynamic power management for Sumo/Palm Radeon APUs. It parses ATOM BIOS platform and PowerPlay tables, builds Sumo power states, programs SCLK DPM levels, voltage indexes, deep-sleep dividers, boost/TDP limits, clock and power gating, thermal thresholds, UVD clock sequencing, and forced performance levels.

## Important APIs/Data Structures

- `sumo_get_pi()` retrieves `struct sumo_power_info` from `rdev->pm.dpm.priv`; `sumo_get_ps()` retrieves per-state `struct sumo_ps` from `radeon_ps::ps_priv`.
- Public DPM entry points include `sumo_dpm_init()`, `sumo_dpm_setup_asic()`, `sumo_dpm_enable()`, `sumo_dpm_late_enable()`, `sumo_dpm_disable()`, `sumo_dpm_pre_set_power_state()`, `sumo_dpm_set_power_state()`, `sumo_dpm_post_set_power_state()`, `sumo_dpm_fini()`, current clock/voltage getters, debugfs printing, and forced-level control.
- BIOS parsing uses local unions for PowerPlay, clock-info, power-state, and integrated-system-info table variants.
- Helper tables `sumo_utc[]` and `sumo_dtc[]` provide default up/down trend thresholds for fifteen trend counters.
- Programming helpers manage BSP/AT trend registers, SCLK dividers, voltage levels, GNB slow flags, power-level valid bits, boost state patching, NB voltage notifications, thermal ranges, and deep sleep.

## Control Flow

Initialization allocates `sumo_power_info`, sets feature flags, reads integrated system info revision 6, constructs boot/ACPI state, obtains platform caps, parses PowerPlay states and Sumo clock entries, initializes defaults, and enables DPM/boost according to firmware data.

ASIC setup initializes the optional dynamic M3 arbiter, records the running SMU firmware version, programs the ACPI SCLK level, enables static ACPI PM, and calls the SMU-control hook. Enable programs boot state level 0, BSP and trend filters, thermal throttling timers, display-change timeout, voltage scaling, SSTP/VC defaults, CNB thermal masks, starts SCLK DPM, waits for level 0, enables deep sleep and boost timer when configured, then records the boot state as current.

Power-state switching is staged. Pre-set copies the requested state and applies dynamic rules for thermal states, boost eligibility, NB PS1 forcing, minimum SCLK, deep-sleep divider selection, and GNB slow flags. Set-state sequences UVD clocks before lowering SCLK, disables boost, patches boost level, notifies SMU before NB voltage changes, forces level 0, reprograms levels, workload masks, BSP, AT, and NB P-state flags, exits forced mode, posts NB notification, re-enables boost, then sequences UVD clocks after raising SCLK. Post-set stores the requested state as current.

Disable unwinds clock/power gating, deep sleep, VC, DPM enable, voltage scaling, thermal IRQs, and restores current state to boot. Fini frees per-state `sumo_ps` objects, the state array, and private power-info allocation.

## Dependencies

The file includes `radeon.h`, `radeon_asic.h`, `sumod.h`, `r600_dpm.h`, `cypress_dpm.h`, `sumo_dpm.h`, and `<linux/seq_file.h>`. It depends on ATOM BIOS parsing, PPLIB structures, Radeon register access macros, clock-divider calculation, `r600_calculate_u_and_p()`, platform-cap parsing, thermal helpers, UVD clock programming, IRQ setup, and Sumo SMU helpers declared in `sumo_dpm.h`.

## Integration Points

- Radeon PM core calls the public `sumo_dpm_*` functions through the ASIC DPM function table.
- `sumo_smc.c` provides firmware version, M3 arbiter initialization, boost timer/TDP programming, power-gating init messaging, and alternate VDDNB notifications.
- `sumod.h` provides every Sumo register and bit field programmed here.
- ATOM BIOS IntegratedSystemInfo and PowerPlay tables supply boot clocks, voltage mappings, M3 arbiter values, boost/TDP data, and per-state DPM levels.
- Debugfs and PM query paths use current SCLK, MCLK, VDDC, and performance-level printers.

## Risks

- Many register sequences depend on family-specific Sumo versus Palm timing values; wrong feature flags can break power gating, especially around UVD.
- Power-state patching uses minimum-clock and deep-sleep heuristics with comments marking uncertain values; incorrect divider choices can underclock below safe limits.
- BIOS table parsing assumes expected table revision and valid offsets; malformed or unsupported tables return errors or can leave partial allocations.
- Boost handling uses fixed DPM level 7 while normal Sumo levels are capped at five, so workload masks and TDP programming must remain consistent.
- Several waits poll with `rdev->usec_timeout` but do not propagate timeout errors, making failures observable only through later behavior.

## Test/Build Signals

- Compile coverage validates cross-file prototypes, ATOM/PPLIB types, and register macro usage.
- Init failures return errors from allocation, integrated system table revision parsing, platform caps, and PowerPlay parsing.
- Enable and transition behavior can be observed through current SCLK/VDDC getters, debugfs current performance level, thermal IRQ enablement, UVD clock changes, and boost state behavior.
- Runtime regressions usually appear as DPM failing to start, stuck current profile index, thermal IRQ issues, UVD playback clock problems, or unstable boost/power-gating transitions.
