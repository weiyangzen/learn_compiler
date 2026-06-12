# Research: sources/linux/arch/arm/mach-orion5x/tsx09-common.h

## Purpose
- Thin declaration header for the shared QNAP TS-x09 helpers. It exists to expose the power-off hook, MAC-discovery routine, and Ethernet platform-data object to per-board setup files.

## Important APIs/Data Structures
- Prominent symbols in this file include `qnap_tsx09_power_off`, `qnap_tsx09_eth_data`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
