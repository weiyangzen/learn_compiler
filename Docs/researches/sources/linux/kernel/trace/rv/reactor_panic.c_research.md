# Research: sources/linux/kernel/trace/rv/reactor_panic.c

## Purpose
Provides a dynamically registered RV reactor that panics the kernel when a monitor reports an exception.

## Important APIs/Data Structures
- `rv_panic_reaction()` forwards the formatted violation message to `vpanic()`.
- `rv_panic` registers the `panic` reactor name and description through the public reactor API.

## Control Flow
- Module init registers the reactor; module exit unregisters it.
- When selected for a monitor and reacting is on, `rv_react()` calls the panic callback with the monitor message.

## Dependencies
- Depends on `linux/rv.h`, module infrastructure, and the RV reactor registry.

## Integration Points
- Appears in `available_reactors` after module load and can be selected through a monitor's `reactors` tracefs file.

## Risks
- This reactor intentionally halts the system, so it is appropriate only when violations are fatal.
- Registration return is ignored in module init, so duplicate-name failures would not stop module load in this source.

## Test/Build Signals
- Build signal is successful module compilation.
- Runtime signal is the `panic` reactor appearing in tracefs and invoking panic on a forced monitor violation.
