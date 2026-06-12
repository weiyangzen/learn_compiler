# Research: sources/linux/kernel/trace/rv/reactor_printk.c

## Purpose
Provides a dynamically registered RV reactor that prints monitor exception messages to the kernel log.

## Important APIs/Data Structures
- `rv_printk_reaction()` forwards the formatted violation message to `vprintk_deferred()`.
- `rv_printk` registers the `printk` reactor name and description through the public reactor API.

## Control Flow
- Module init registers the reactor; module exit unregisters it.
- When selected and reacting is on, monitor exceptions call the deferred printk callback.

## Dependencies
- Depends on `linux/rv.h`, module infrastructure, and the RV reactor registry.

## Integration Points
- Appears in `available_reactors` after module load and can be selected per monitor via tracefs.

## Risks
- Deferred printk avoids some immediate-context issues but still depends on log availability and rate behavior.
- Registration return is ignored in module init, so duplicate-name failures would not stop module load in this source.

## Test/Build Signals
- Build signal is successful module compilation.
- Runtime signal is a `printk` reactor entry and a kernel log message on monitor violation.
