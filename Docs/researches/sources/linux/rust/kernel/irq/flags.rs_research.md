# Research: sources/linux/rust/kernel/irq/flags.rs

## Purpose
This file defines the typed flag set used when registering IRQ handlers from Rust. It wraps C `IRQF_*` values and provides basic bitwise composition.

## Important APIs and Data Structures
- `pub struct Flags(c_ulong)` stores IRQ flags.
- Associated constants include trigger modes, `SHARED`, `PROBE_SHARED`, `TIMER`, `PERCPU`, `NOBALANCING`, `IRQPOLL`, `ONESHOT`, suspend/resume flags, threading flags, `NO_AUTOEN`, and `NO_DEBUG`.
- `Flags::into_inner` returns the raw `c_ulong` for request code.
- `const fn new(value: u32)` checks the C flag fits in `c_ulong`.
- `BitOr`, `BitAnd`, and `Not` combine flags.

## Control Flow
Each associated constant calls `Flags::new`, which performs a compile-time width check. Runtime use is simple value composition: OR combines flags, AND masks flags, and NOT flips all bits in the underlying `c_ulong`.

## Dependencies
The file depends on generated `bindings::IRQF_*` constants, kernel prelude C integer aliases, and `build_assert!`.

## Integration Points
The IRQ request/registration module consumes `Flags::into_inner` when calling C interrupt registration APIs. Drivers combine constants to describe sharing, trigger type, suspend behavior, and threaded interrupt behavior.

## Risks
`Not` does not mask to known IRQF bits, so callers can create values with many undefined bits if they pass inverted flags directly to registration. The file does not validate combinations; lower layers and C request APIs are expected to reject invalid mixes. Constants must track kernel binding values exactly.

## Test/Build Signals
No local tests are present. Build-time assertions verify each C flag fits into `c_ulong`; request-module compilation verifies `into_inner` integration.
