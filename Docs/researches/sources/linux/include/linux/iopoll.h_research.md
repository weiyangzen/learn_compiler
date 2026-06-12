# Research: sources/linux/include/linux/iopoll.h

## Purpose
This header provides polling macros for repeatedly executing an operation or reading an MMIO/register value until a condition becomes true or a timeout expires. It offers sleeping and atomic variants and typed convenience wrappers for common `readb/readw/readl/readq` accessors.

## Important APIs/Data Structures
The core macros are `poll_timeout_us()` and `poll_timeout_us_atomic()`. Read-oriented wrappers include `read_poll_timeout()`, `read_poll_timeout_atomic()`, `readx_poll_timeout()`, and `readx_poll_timeout_atomic()`. Typed helpers cover normal and relaxed byte, word, long, and quad reads, such as `readl_poll_timeout()` and `readl_relaxed_poll_timeout_atomic()`.

## Control Flow
The sleeping macro optionally sleeps before the first operation, then loops: checks timeout, executes `op`, tests `cond`, returns 0 on success, returns `-ETIMEDOUT` after expiration, otherwise sleeps and relaxes the CPU. The atomic variant uses `udelay()` and an internal countdown instead of timekeeping, making it usable when timekeeping is suspended. Read wrappers assign `val = op(args)` as the polled operation.

## Dependencies
The header includes kernel basics, types, ktime, delay, errno, and I/O accessors. Sleeping variants rely on `usleep_range()` and `might_sleep_if()`, while atomic variants rely on `udelay()` and `cpu_relax()`.

## Integration Points
Device drivers use these macros for hardware status registers, reset completion, firmware handshakes, and bus-ready polling. The typed wrappers integrate directly with MMIO accessors from `linux/io.h`.

## Risks
Sleeping variants must not be used from atomic context when sleep or timeout parameters are nonzero. Atomic variants can underestimate wall-clock time and busy-wait the CPU. The condition is evaluated after each operation, so `val` must be valid for the condition. Infinite polling is possible with timeout 0.

## Test/Build Signals
Compile tests should instantiate macros with all typed accessors used by drivers. Runtime tests should cover immediate success, delayed success, timeout, sleep-before-read, atomic delay-before-read, and no-timeout cases using mock registers where possible.
