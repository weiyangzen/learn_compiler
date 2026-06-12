# Research: sources/linux/drivers/cpuidle/cpuidle-clps711x.c

## Purpose
This driver provides a single cpuidle state for CLPS711X platforms by writing a magic halt value to an MMIO register.

## Important APIs/Data Structures
- `clps711x_halt` stores the mapped halt register.
- `clps711x_cpuidle_halt()` writes `0xaa` to that register.
- `clps711x_idle_driver` exposes one state named `HALT`.

## Control Flow
- Probe maps the single MMIO resource and registers the static cpuidle driver.
- The only idle state writes the halt command and returns the state index.

## Dependencies
- Generic cpuidle framework.
- MMIO resource mapping from the platform device.

## Integration Points
- Enabled by `CONFIG_ARM_CLPS711X_CPUIDLE`.
- Uses `builtin_platform_driver_probe()` with a minimal probe-only lifecycle.

## Risks
- The implementation assumes the magic register write is sufficient and safe on every targeted CLPS711X platform instance.
- There is no fallback state beyond this single halt operation.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-clps711x.o`.
- Runtime success means the halt register maps correctly and the driver registers one idle state.
