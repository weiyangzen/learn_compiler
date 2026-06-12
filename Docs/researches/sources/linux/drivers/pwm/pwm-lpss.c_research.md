# Research: sources/linux/drivers/pwm/pwm-lpss.c

## Purpose
Shared Intel Low Power Subsystem PWM core used by PCI and platform wrappers. It implements register programming, runtime PM integration, SoC board data, and PWM state readback.

## Important APIs/Data Structures
- `struct pwm_lpss_boardinfo` provides fixed clock rate, channel count, base-unit bit width, bypass behavior, and AML quirk flag.
- `struct pwm_lpss_chip` stores MMIO base and boardinfo.
- Exported boardinfo objects cover BayTrail, Braswell, Broxton, and Tangier.
- Exported `devm_pwm_lpss_probe()` allocates/registers the PWM chip.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
`devm_pwm_lpss_probe()` allocates a chip, stores base/info, sets ops, and registers. Apply gets runtime PM on first enable, waits for any pending `PWM_SW_UPDATE`, computes base unit and on-time divider, writes the control register, sets SW_UPDATE, waits for update completion, and enables either before or after update depending on bypass mode. Disable clears `PWM_ENABLE` and drops runtime PM. get_state resumes the device, reads base unit/on-time divider/enable, reconstructs period and duty, and releases runtime PM.

## Dependencies
Depends on MMIO access, readl polling, runtime PM, PWM core, and wrappers that supply resources and boardinfo.

## Integration Points
Exports symbols in namespace `PWM_LPSS` for `pwm-lpss-pci.c` and `pwm-lpss-platform.c`. Hardware instances expose one or four PWM channels based on boardinfo.

## Risks
Updating while `PWM_SW_UPDATE` is still set can freeze hardware, so polling failures are significant. Period/duty conversion is approximate and bounded by base-unit bit width and 8-bit on-time divider. Runtime PM reference leaks are possible if errors occur on first enable; the code explicitly puts PM on prepare failure. Bypass variants require different enable ordering.

## Test/Build Signals
Build with the wrappers and namespace import support. Runtime tests should cover SW_UPDATE timeout, bypass and non-bypass enable ordering, get_state math, PM reference balance, and all exported boardinfo variants.
