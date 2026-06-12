# Research: sources/linux/include/uapi/linux/irqnr.h

## Purpose
`irqnr.h` exposes the UAPI definition of `NR_IRQS`, the nominal maximum number of IRQs visible through interfaces that need this constant.

## Important APIs/Data Structures
The header defines only `NR_IRQS`, with a fallback value of 1 when not already defined.

## Control Flow
Consumers include the header and use `NR_IRQS` as a compile-time bound when no architecture-specific value has already been supplied.

## Dependencies
The header has no includes and no data structures.

## Integration Points
It can be included by low-level tooling or compatibility code that needs a stable IRQ-count macro without pulling in broader kernel internals.

## Risks
The fallback value is not a real hardware capacity. User space should not rely on it as an authoritative runtime IRQ count on modern systems.

## Test/Build Signals
Build tests should verify inclusion with and without a preexisting `NR_IRQS` definition. Runtime tests should use procfs/sysfs or other runtime sources for actual IRQ enumeration rather than this fallback.
