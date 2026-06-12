# Research: sources/linux/tools/lib/subcmd/sigchain.c

## Purpose
Maintains a small stack of signal handlers so code can temporarily install common handlers and later restore the previous one.

## Important APIs/Data Structures
`struct sigchain_signal` stores old handlers, count, and allocation. Static `signals[SIGCHAIN_MAX_SIGNALS]` stores stacks per signal. Public APIs are `sigchain_pop()` and `sigchain_push_common()`.

## Control Flow
`sigchain_push()` validates the signal number, grows the old-handler array, installs the new handler, and records the prior handler. `sigchain_pop()` restores the most recent handler. `sigchain_push_common()` pushes the same handler for SIGINT, SIGHUP, SIGTERM, SIGQUIT, and SIGPIPE.

## Dependencies
Uses `signal.h`, `subcmd-util.h`, and `sigchain.h`.

## Integration Points
Used by pager handling to wait for the pager before re-raising terminating signals.

## Risks
Only signals below 32 are supported. Push failures in `sigchain_push_common()` are ignored. Global stacks are not thread-safe.

## Test/Build Signals
Tests should verify push/pop restoration, invalid signal rejection, and behavior for common signals using harmless handlers.
