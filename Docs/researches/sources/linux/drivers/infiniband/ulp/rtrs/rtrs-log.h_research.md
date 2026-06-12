# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-log.h

## Purpose

This header centralizes RTRS logging macros. It prefixes messages with an RTRS object's `sessname` and maps client/server/common code to kernel `pr_*` logging helpers, including ratelimited variants.

## Important APIs/Data Structures

- `rtrs_log(fn, obj, fmt, ...)` is the base macro. It expands to `fn("<%s>: " fmt, obj->sessname, ...)`.
- `rtrs_err()`, `rtrs_wrn()`, and `rtrs_info()` map to `pr_err`, `pr_warn`, and `pr_info`.
- `rtrs_err_rl()`, `rtrs_wrn_rl()`, and `rtrs_info_rl()` map to ratelimited kernel logging helpers.
- The macros assume `obj` points to a structure with a `sessname` field, such as `struct rtrs_path` or compatible client/server objects.

## Control Flow

- There is no runtime control flow in this header. Call sites expand the macros directly at compile time.
- The first macro argument selects the kernel logging function, while `obj->sessname` supplies the common RTRS context prefix.

## Dependencies

- Depends on kernel `pr_err`, `pr_warn`, `pr_info`, and ratelimited equivalents being visible at call sites.
- Depends on call-site objects exposing `sessname`; misuse with a non-compatible object fails at compile time or can produce invalid memory access if cast incorrectly.

## Integration Points

- Used throughout `rtrs.c`, `rtrs-clt.c`, `rtrs-srv.c`, and sysfs code for consistent diagnostics.
- Relies on each source file's `pr_fmt` definition to add module and line context before the RTRS session prefix.
- Useful for correlating client/server logs by path or session name during connection setup, IO completion, heartbeat, and teardown.

## Risks

- The macro is type-agnostic and does not validate the object shape beyond C field access; passing the wrong pointer type is easy in generic helper code.
- If `sessname` is not initialized, logs can be misleading or expose temporary address-derived names.
- Format-string mistakes are not hidden by the wrapper, so call sites still need normal `printf` format care.

## Test/Build Signals

- Build signal: all macro call sites compile with objects that have a `sessname` member and correct format arguments.
- Runtime signal: RTRS logs include `<session>` prefixes together with each module's `pr_fmt` line number.
- Failure signal: compiler errors around `obj->sessname` identify incompatible macro use early.
