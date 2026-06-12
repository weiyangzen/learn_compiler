# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.c

## Purpose
`s5p_mfc_pm.c` manages clocks and runtime power for the Samsung MFC device. It discovers variant-defined clocks, enables runtime PM, prepares/enables clocks during power-up, and coordinates software clock gating around command execution.

## Important APIs/Data Structures
- `s5p_mfc_init_pm()` initializes `dev->pm` from `dev->variant`, gets all required/optional clocks, selects the clock gate when configured, and enables runtime PM.
- `s5p_mfc_final_pm()` disables runtime PM.
- `s5p_mfc_clock_on()` and `s5p_mfc_clock_off()` enable/disable the selected software-gated clock.
- `s5p_mfc_power_on()` resumes runtime PM and prepares/enables all clocks.
- `s5p_mfc_power_off()` restores the gate clock, disables/unprepares all clocks, and runtime-suspends the device.
- `struct s5p_mfc_pm` stores clock names, clock handles, the runtime PM device, and the optional gate clock.

## Control Flow
Initialization loops over the variant clock list. Missing additional clocks are tolerated when the missing clock is not index zero; the first clock is effectively required. Power-on resumes the PM device, enables each clock, and on success disables the gate clock to prepare for later software gating. If a clock enable fails, already-enabled clocks are unwound and runtime PM is put. Power-off performs the inverse sequence and calls `pm_runtime_put_sync()`.

## Dependencies
This file depends on Linux clock, platform-device, runtime PM, error-pointer APIs, MFC common structures, variant clock metadata, and debug/error logging.

## Integration Points
Probe/remove paths call PM init/final. Hardware operation schedulers call `s5p_mfc_clock_on()` before issuing work and `s5p_mfc_clock_off()` when no command was scheduled or after completion paths release hardware. System/runtime suspend and resume paths depend on `s5p_mfc_power_on()` and `s5p_mfc_power_off()`.

## Risks
`clk_enable()`/`clk_disable()` are called on `pm->clock_gate`; this must be valid when software clock gating is used. Optional clock handling only treats additional `-ENOENT` clocks as optional. Clock/PM reference imbalance can leave hardware inaccessible or powered when idle. The gate clock is disabled after all clocks are prepared, so later users must explicitly gate it on around register access.

## Test/Build Signals
Build checks clock and PM API use. Runtime validation should cover variants with one clock, multiple clocks, missing optional clocks, clock-enable failure unwinding, runtime PM resume/put balance, and encode/decode workloads that repeatedly gate clocks.
