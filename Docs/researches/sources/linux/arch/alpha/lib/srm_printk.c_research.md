# Research: sources/linux/arch/alpha/lib/srm_printk.c

## Purpose
Formats kernel messages for the Alpha SRM console path and normalizes newline handling for firmware output.

## Important APIs/Data Structures
- This file is primarily internal plumbing, so its important interface is the object or header contract itself.

## Control Flow
`srm_printk()` formats into a local buffer with `vsprintf()`, counts newline characters, optionally rewrites the string in-place so each `
` becomes `
`, and then forwards the result to `srm_puts()`. The control flow is intentionally simple because the hard problem here is firmware I/O compatibility, not formatting policy.

## Dependencies
- Header dependencies: `linux/kernel.h` and `asm/console.h`.

## Integration Points
This file is firmware-facing glue that sits above `srm_puts()` and below ordinary Alpha diagnostics that need to speak to the SRM console.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- The file tends to trade readability for low-level efficiency, so future modifications need careful review against the original architectural assumptions.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/kernel.h` and `asm/console.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
