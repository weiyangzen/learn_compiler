# Research: sources/linux/drivers/watchdog/pretimeout_panic.c

## Purpose
This file implements the `panic` watchdog pretimeout governor. It turns a watchdog pretimeout notification into an immediate kernel panic.

## Important APIs/data structures
`pretimeout_panic()` is the governor callback and calls `panic()`. `watchdog_gov_panic` is a `struct watchdog_governor` named `"panic"`.

## Control flow
Module init registers the governor with watchdog core. Module exit unregisters it. When watchdog core dispatches a pretimeout event to this governor, the callback panics with a fixed message.

## Dependencies
The file depends on watchdog pretimeout governor support through `watchdog_pretimeout.h`, kernel panic support, and module infrastructure.

## Integration points
It is selected through the watchdog pretimeout governor mechanism. Hardware drivers with pretimeout interrupts integrate by calling `watchdog_notify_pretimeout()`.

## Risks
Selecting this governor deliberately converts a recoverable pretimeout notification into a panic path. The panic message does not identify the watchdog device ID, so multi-watchdog diagnostics rely on surrounding logs.

## Test/build signals
Build requires watchdog governor APIs. Runtime testing should usually be done in a controlled environment: register governor, select `panic`, trigger a pretimeout, and verify panic behavior and unregister path when not triggered.
