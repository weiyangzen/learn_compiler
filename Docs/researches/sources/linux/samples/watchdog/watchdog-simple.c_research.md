# Research: sources/linux/samples/watchdog/watchdog-simple.c

## Purpose
`watchdog-simple.c` is a minimal userspace watchdog pinger. It opens `/dev/watchdog` and writes a byte every ten seconds to keep the hardware or software watchdog from firing.

## Important APIs/data structures
It uses POSIX `open`, `write`, `sleep`, and `close`, with `O_WRONLY` against `/dev/watchdog`.

## Control flow
`main()` opens the watchdog device, exits on failure, then enters an infinite loop writing one NUL byte and sleeping ten seconds. If a write does not return one byte, it breaks, closes the fd, and returns `-1`.

## Dependencies
It depends on a watchdog device node, appropriate permissions, and a watchdog driver that accepts write keepalives.

## Integration points
The program exercises the kernel watchdog userspace ABI and can be built by the sample makefile.

## Risks
Opening `/dev/watchdog` can arm a watchdog, and abnormal process termination may leave watchdog behavior to driver policy. The program has no signal handling or magic-close logic.

## Test/build signals
Build via the watchdog sample makefile. Runtime success is quiet continued operation; failure prints `watchdog` perror or returns after a failed write.
