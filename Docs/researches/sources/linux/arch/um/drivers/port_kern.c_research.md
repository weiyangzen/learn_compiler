# Research: sources/linux/arch/um/drivers/port_kern.c

## Purpose
Kernel-side coordination for the `port:` channel backend. It manages listener sockets, accepted telnet-style connections, helper-process handoff, and wakeup of waiting UML lines.

## Important APIs/data structures
Important structures are `port_list`, `port_dev`, and `connection`. Core routines are `port_data`, `port_wait`, `port_interrupt`, `pipe_interrupt`, `port_accept`, `port_remove_dev`, and `free_port`.

## Control flow
Each configured TCP port gets a shared `port_list` with a listener fd and accept IRQ. Listener readiness schedules `port_work_proc`, which repeatedly accepts connections and launches the helper handshake path from `port_user.c`. The helper sends back the real connected fd over a Unix socketpair; `pipe_interrupt` moves the completed connection from `pending` to `connections` and completes a waiter so `port_wait` can hand the fd to a specific UML line.

## Dependencies
Depends on `port_user.c` for actual listener creation and helper spawning, and on UML IRQ plus OS wrapper APIs.

## Integration points
Used through `port_user.c` by the `port_ops` channel backend, and therefore by the generic line/channel framework.

## Risks
This code is concurrency heavy: accept IRQs, workqueues, completions, and linked lists all interact. The no-waiter path also deliberately writes a diagnostic banner to unexpected clients, which is user-visible behavior that tests can depend on.

## Test/build signals
Signals are successful binding to the configured TCP port, telnet or netcat connections reaching a waiting console, and cleanup of helper pids and listener IRQs at shutdown.
