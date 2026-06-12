# Research: sources/linux/arch/um/drivers/stdio_console.h

## Purpose
Tiny header for stdio-console-specific declarations.

## Important APIs/data structures
Declares `save_console_flags` only.

## Control flow
There is no flow in this header itself; it exists to publish a console-related helper signature to other UML console code.

## Dependencies
Depends only on include guards at this scope.

## Integration points
Acts as a narrow declaration point for stdio-console-adjacent code.

## Risks
Low, though stale declarations would surface only at link time if consumers drift.

## Test/build signals
Compilation of the console sources is the relevant signal.
