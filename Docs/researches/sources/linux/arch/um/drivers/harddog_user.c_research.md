# Research: sources/linux/arch/um/drivers/harddog_user.c

## Purpose
Host-side launcher and ping path for the UML watchdog helper process.

## Important APIs/data structures
Defines `struct dog_data`, `pre_exec`, `start_watchdog`, `stop_watchdog`, and `ping_watchdog`.

## Control flow
The launcher creates two pipes, configures a child process so its stdio points at the pipes, chooses either `-mconsole <socket>` or `-pid <umlpid>` helper arguments, waits for a one-byte readiness handshake, then returns the fd pair to the kernel driver. Pings are a single newline write.

## Dependencies
Depends on `os.h` helper-launch APIs and on the external `/usr/bin/uml_watchdog` utility.

## Integration points
Used only by `harddog_kern.c` in this subset, but it is where the real host interaction occurs.

## Risks
Hard-coded helper paths and handshake assumptions are the main fragility. If the helper is absent or its startup protocol changes, `/dev/watchdog` open fails.

## Test/build signals
Signals are successful helper spawn, receipt of the synchronization byte, and periodic successful writes from `ping_watchdog`.
