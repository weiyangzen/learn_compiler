# Research: sources/linux/arch/um/drivers/stderr_console.c

## Purpose
Minimal early/auxiliary console that writes printk output directly to host stderr.

## Important APIs/data structures
Defines `stderr_console_write`, the `stderr_console` registration object, and setup/init hooks via `stderr=` boot option and initcalls.

## Control flow
If `stderr=<nonzero>` is present, `stderr_console_init` registers the console very early. A later initcall always unregisters it so `/dev/console` becomes usable once the real console stack is up.

## Dependencies
Depends on `generic_write` from `chan_user.c` and the kernel console framework.

## Integration points
Enabled by `CONFIG_STDERR_CONSOLE` and independent of the main line/channel framework.

## Risks
The late unregister is important; historical comments note that leaving the console registered broke `/dev/console` opens.

## Test/build signals
Signals are early stderr printk visibility and later successful handoff to the normal console implementation.
