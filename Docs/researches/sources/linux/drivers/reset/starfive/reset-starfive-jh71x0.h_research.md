# Research: sources/linux/drivers/reset/starfive/reset-starfive-jh71x0.h

## Purpose
Declares the shared StarFive JH71x0 reset registration helper.

## Important APIs/Data Structures
The header exposes `reset_starfive_jh71x0_register()` with device, OF node, assert/status MMIO bases, optional asserted-status bitmap, reset count, and owner module arguments.

## Control Flow
No runtime logic is present. The function declaration defines the interface between SoC-specific wrappers and the shared implementation.

## Dependencies
Relies on declarations for `struct device`, `struct device_node`, `void __iomem`, and `struct module` being available from includers or kernel headers.

## Integration Points
Included by JH7100, JH7110, and the shared implementation file.

## Risks
Callers must pass correctly mapped assert/status base pointers and a reset count matching the hardware domain. The optional asserted bitmap changes status polarity semantics.

## Test/Build Signals
Build signal is successful compilation of both SoC-specific files against the helper prototype.
