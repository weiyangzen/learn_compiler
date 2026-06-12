# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.h

## Purpose
`s5p_mfc_pm.h` declares the MFC power-management and clock-control helpers used across the Samsung MFC driver.

## Important APIs/Data Structures
- `s5p_mfc_init_pm()` and `s5p_mfc_final_pm()` manage PM subsystem lifetime for the device.
- `s5p_mfc_clock_on()` and `s5p_mfc_clock_off()` control the software gate clock around hardware use.
- `s5p_mfc_power_on()` and `s5p_mfc_power_off()` perform full runtime PM and clock prepare/enable transitions.
- The declarations operate on `struct s5p_mfc_dev`.

## Control Flow
The header has no executable flow. It separates full power transitions from short clock-gating operations, reflecting the runtime sequence implemented in `s5p_mfc_pm.c`.

## Dependencies
Consumers must have `struct s5p_mfc_dev` visible through common MFC headers. The implementation depends on Linux clocks and runtime PM, but this header keeps those details out of users.

## Integration Points
The core probe/remove and suspend/resume code uses the init/final and power helpers. Version-specific operation schedulers use the clock helpers when taking and releasing hardware work.

## Risks
Misusing clock-only helpers before full power-on can access disabled hardware. The API returns errors for init, clock-on, power-on, and power-off, but `clock_off()` and finalization are void, so callers must manage ordering explicitly.

## Test/Build Signals
Build ensures the declarations match `s5p_mfc_pm.c`. Runtime signals include successful runtime PM transitions and balanced clock gating during repeated MFC jobs.
