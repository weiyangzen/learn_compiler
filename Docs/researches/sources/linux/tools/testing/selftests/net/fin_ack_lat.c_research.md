# Research: sources/linux/tools/testing/selftests/net/fin_ack_lat.c

## Purpose

`fin_ack_lat.c` is a small TCP loopback stress helper used to expose latency spikes related to FIN/ACK handling races. It creates a local TCP server on an ephemeral port, forks a client, and repeatedly measures how long a connect-send-read-close cycle takes.

## Important APIs and Data Structures

- `timediff()` computes microsecond latency between two `timeval` values.
- `client()` opens a TCP socket, enables abortive close through `SO_LINGER`, enables `TCP_NODELAY`, connects to `127.0.0.1`, sends an integer, waits for a read result, and prints only high-latency iterations.
- `server()` accepts connections, reads one integer, and closes the accepted socket.
- `sig_handler()` attempts to terminate the child process when the parent receives `SIGTERM`.
- `child_pid` stores the forked client process ID for signal cleanup.

## Control Flow

`main()` installs a SIGTERM handler, creates an IPv4 TCP socket, enables reuse options, binds to `INADDR_ANY` port `0`, listens, obtains the dynamically assigned port with `getsockname()`, and forks. The child runs the client loop against the chosen port. The parent runs the server accept loop. Each client iteration measures elapsed time from before socket creation until after the read attempt, accumulates average latency, and prints the local ephemeral port plus latency details if an iteration takes at least 100 milliseconds.

## Dependencies

The program depends on standard POSIX and Linux socket APIs: `socket`, `setsockopt`, `bind`, `listen`, `getsockname`, `fork`, `accept`, `connect`, `send`, `read`, `close`, `signal`, and `kill`. It uses IPv4 loopback, TCP, `SO_LINGER`, `SO_REUSEADDR`, `SO_REUSEPORT`, and `TCP_NODELAY`.

## Integration Points

This helper is run by `fin_ack_lat.sh`, which treats any line printed to stdout as a detected latency spike. It is a generated/compiled selftest helper in the net selftests and is intended to run from the directory where the `fin_ack_lat` binary exists.

## Risks

The signal handler calls `kill(SIGTERM, child_pid)`, whose argument order is suspicious because `kill()` expects process ID first and signal second. If exercised, cleanup may not terminate the intended process. The client sends an uninitialized integer buffer, though payload content is irrelevant to the latency check. The server closes without replying, so the client read path relies on close/error behavior rather than an application-level response. The infinite loops require an external timeout or wrapper cleanup.

## Test and Build Signals

Successful build requires normal C library and networking headers. Runtime success for the wrapper is silence on stdout during the test window. Any printed `port: ..., lat: ..., avg: ..., nr: ...` line indicates a latency spike greater than or equal to 100 milliseconds and causes the shell wrapper to fail.
