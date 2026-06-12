# Research: sources/linux/tools/virtio/virtio-trace/trace-agent-ctl.c

## Purpose
Control-plane helper for the virtio trace agent, handling host messages and signal-driven shutdown state.

## Important APIs/data structures
Provides `rw_ctl_init()` and internal signal/wait helpers for control file descriptors.

Observed top-level signals: `#define _GNU_SOURCE`, `#define HOST_MSG_SIZE		256`, `#define EVENT_WAIT_MSEC		100`, `static void signal_handler(int sig)`, `int rw_ctl_init(const char *ctl_path)`, `static int wait_order(int ctl_fd)`.

## Control flow
Initializes the control channel, polls for host orders, and responds to termination signals by updating agent control state.

## Dependencies
Uses fcntl, poll, signal, stdio/stdlib/unistd, and `trace-agent.h`.

## Integration points
Called by the main trace agent to synchronize reader/writer threads with external control events.

## Risks
Polling timeouts and signal handling must avoid leaving worker threads blocked.

## Test/build signals
Runtime validation requires the control path to initialize and receive/handle orders without deadlock.
