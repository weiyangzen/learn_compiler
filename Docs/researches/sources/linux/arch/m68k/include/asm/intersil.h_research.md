# Research: sources/linux/arch/m68k/include/asm/intersil.h

## Purpose
Describes the Intersil 7170 real-time clock/register block used on Sun3-class m68k systems.

## Important APIs/Data Structures
- Defines command bit macros for frequency, 12/24-hour mode, run/stop, interrupt enable, and test mode.
- Provides `struct intersil_dt`, `struct intersil_7170`, the `intersil_clock` cast macro, and `intersil_clear()`.

## Control Flow
- Callers program `cmd_reg`, inspect or update `counter` and `alarm`, and clear pending interrupts by reading `int_reg` through `intersil_clear()`.

## Dependencies
- Uses the external `clock_va` mapping supplied by board setup.

## Integration Points
- Supports RTC/timekeeping and possibly periodic interrupt code on Sun3 hardware.
- The register-layout structs are the contract between platform mapping code and higher-level clock drivers.

## Risks
- The register bytes are raw hardware order; any incorrect access width or mapping offset would corrupt RTC state.
- `clock_va` must point at the correct MMIO region before the convenience macros are safe.

## Test/Build Signals
- Build signal is successful compilation of RTC code using these structs/macros.
- Runtime validation includes reading stable time fields and acknowledging RTC interrupts via `intersil_clear()`.
