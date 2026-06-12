# Research: sources/linux/include/linux/mfd/wm831x/irq.h

## Purpose
This header defines the WM831x Linux IRQ numbering contract and the register bit masks for the device interrupt controller. It is a shared MFD interface: child drivers use the `WM831X_IRQ_*` constants to request logical sub-IRQs, while the IRQ controller implementation uses the register masks to read status, configure the parent IRQ pin, and mask or unmask nested interrupt sources.

## Important APIs/Data Structures
There are no functions or C structs in this file. The primary API is the numeric IRQ namespace: `WM831X_IRQ_TEMP_THW` through `WM831X_IRQ_UV_DC4`, with `WM831X_NUM_IRQS` set to 58. The register API is a generated-style set of bit definitions for system interrupt summary, five interrupt status registers, `IRQ Config`, and matching mask registers. Each field usually has value, `_MASK`, `_SHIFT`, and `_WIDTH` macros.

Important groups include GPIO IRQs 1-16, ON key, power-path manager events, watchdog timeout, RTC alarm/periodic events, charger events, touchscreen, AUXADC comparators, current sinks, high-current DCDC warnings, and under-voltage reports for LDO/DCDC rails.

## Control Flow
The header has no executable control flow. Runtime flow is implied by the hardware layout: a top-level system interrupt summary register identifies broad groups, status registers expose latched child events, and mask registers suppress selected events. Consumers combine a logical IRQ number with the WM831x IRQ domain/base created elsewhere, then the interrupt controller maps register status bits back to these constants.

## Dependencies
This file is self-contained aside from normal preprocessor inclusion. It assumes the surrounding WM831x MFD core owns register I/O and IRQ-domain setup. No Linux headers are included directly.

## Integration Points
The logical IRQ constants integrate with child drivers for GPIO, watchdog, RTC, charger/power, touchscreen, AUXADC, regulator, and current-sink events. The `WM831X_IRQ_OD` field in `IRQ Config` is tied to board configuration that selects open-drain versus CMOS IRQ signaling.

## Risks
The IRQ numbering is ABI-like within the driver stack: changing values breaks child-driver mappings. `WM831X_IRQ_CHG_OV` is 27 while 28 is not assigned in the visible list, so code must not assume every number maps to a named event. Status and mask macros have very similar names; using an interrupt-status bit where a mask bit is expected may silently target the wrong register.

## Test/Build Signals
Build coverage comes from compiling WM831x MFD and child drivers that include this header. Useful runtime signals are successful nested IRQ registration, correct event delivery for GPIO/RTC/watchdog/regulator faults, and no spurious interrupts when corresponding `*_MASK` bits are enabled.
