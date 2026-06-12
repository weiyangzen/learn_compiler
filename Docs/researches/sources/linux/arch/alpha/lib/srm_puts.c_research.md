# Research: sources/linux/arch/alpha/lib/srm_puts.c

## Purpose
Pushes raw strings to the Alpha firmware console callback interface while tolerating partial writes.

## Important APIs/Data Structures
- This file is primarily internal plumbing, so its important interface is the object or header contract itself.

## Control Flow
`srm_puts()` immediately returns if callback remapping is not ready. Otherwise it loops until `callback_puts()` has accounted for the requested length, masking the firmware return value to 32 bits and advancing the source pointer by the reported amount each round.

## Dependencies
- Header dependencies: `linux/string.h` and `asm/console.h`.

## Integration Points
The file depends on callback state prepared during Alpha MM/SRM setup and is the lowest-level string output primitive used by the SRM-side logging path.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- The file tends to trade readability for low-level efficiency, so future modifications need careful review against the original architectural assumptions.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/string.h` and `asm/console.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
