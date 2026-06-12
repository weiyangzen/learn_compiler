# Research: sources/linux/arch/x86/include/asm/mach_timer.h

## Purpose
Provides the default machine-specific PIT-based helpers used during TSC calibration on x86.

## Important APIs/Data Structures
- `CALIBRATE_TIME_MSEC` and `CALIBRATE_LATCH` define the PIT interval used for calibration.
- `mach_prepare_counter()` programs the speaker/PIT channel-2 hardware.
- `mach_countup()` busy-loops until the channel-2 terminal count is reached.

## Control Flow
- Calibration starts by enabling the gate and programming PIT channel 2 in mode 0 with the computed latch value.
- `mach_countup()` then increments a software counter until port `0x61` shows the terminal-count bit, creating a short, low-overhead delay loop for TSC measurement.

## Dependencies
- Relies on port I/O helpers and PIT constants supplied by surrounding x86 timer code.

## Integration Points
- Used by generic x86 TSC calibration logic, especially early boot code that cannot rely on more abstract timer frameworks yet.

## Risks
- This is legacy hardware programming against the PIT and speaker ports; mistakes can skew TSC calibration or hang in a busy loop.
- The comments note that some devices need delays around the PIT programming sequence.

## Test/Build Signals
- The file is the default fallback implementation, which is why the include guard names it as the 'default' machine timer header.
- Successful early-boot TSC calibration is the practical runtime signal that this code path works on a platform.
