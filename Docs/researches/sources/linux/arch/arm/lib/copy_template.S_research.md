# Research: sources/linux/arch/arm/lib/copy_template.S

## Purpose
- Provides the shared forward-copy code template reused by multiple ARM memory and uaccess assembly routines.

## Important APIs/Data Structures
- No strong file-local signal beyond the surrounding ARM subsystem conventions.

## Control Flow
- The template handles alignment cleanup, bulk word copying, and tail-byte completion, while the including file supplies the fault model and public symbol name.

## Dependencies
- No strong file-local signal beyond the surrounding ARM subsystem conventions.

## Integration Points
- Included directly by `memcpy.S`, `copy_from_user.S`, and `copy_to_user.S`, so changes here alter several exported routines at once.

## Risks
- These routines are performance-critical and fault-sensitive; off-by-one or alignment mistakes can silently corrupt memory or user copies across the whole architecture.

## Test/Build Signals
- Successful assembly and linkage into the ARM support library are the main build signals for this file.
