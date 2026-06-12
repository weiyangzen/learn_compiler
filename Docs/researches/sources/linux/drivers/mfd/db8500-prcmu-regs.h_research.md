# Research: sources/linux/drivers/mfd/db8500-prcmu-regs.h

## Purpose
This header defines DB8500 PRCMU register offsets, absolute register expressions based on `prcmu_base`, and bit masks for clocks, PLLs, reset, mailbox, wakeup, DSI, GPIO, ePOD, timer, and power-management controls.

## Important APIs/Data Structures
- `BITS(_start, _end)` constructs contiguous bit masks.
- `PRCM_*` macros name PRCMU management registers and bit fields.
- Clock management masks define divider, PLL source, enable, and 38.4 MHz clock selection fields.
- DSI/PLL, ARM PLL, mailbox, host-access, reset, clamp, and wakeup macros are consumed by the DB8500 PRCMU implementation.

## Control Flow
There is no executable control flow in this header. Runtime behavior comes from `db8500-prcmu.c` using these macros in read/write operations against the mapped PRCMU register base.

## Dependencies
- The macros assume `BIT()` is available from included kernel headers in the C translation unit.
- Many register macros depend on a visible `prcmu_base` pointer in the including file.

## Integration Points
- Included directly by `db8500-prcmu.c`.
- Register constants are used by PRCMU clock, PLL, reset, mailbox, wakeup, and power-state routines.
- The header is tightly bound to DB8500 hardware layout and not a generic public API.

## Risks
- Macros that include `prcmu_base` are context-dependent and cannot be safely reused without that symbol.
- Duplicate definitions such as `PRCM_APE_SOFTRST` and `PRCM_PLLDSI_LOCKP` increase maintenance risk.
- Incorrect masks here affect low-level power, reset, and clock behavior across the SoC.

## Test/Build Signals
- Build failures will surface if a macro is used without `prcmu_base` or `BIT()` in scope.
- Runtime signals are indirect: clock programming, reset behavior, mailbox interrupts, and DSI PLL setup in `db8500-prcmu.c`.
- Hardware bring-up tests are the meaningful validation for these register definitions.
