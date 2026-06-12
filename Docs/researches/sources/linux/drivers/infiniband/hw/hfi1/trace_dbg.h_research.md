# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_dbg.h

## Purpose

`trace_dbg.h` declares the generic HFI1 debug tracepoint family and the `hfi1_cdbg()`/`hfi1_dbg()` logging macros. It provides a reusable varargs trace template and declares one trace event/function pair per debug level.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_dbg` names the debug trace family.
- `MAX_MSG_LEN` documents the intended maximum message size.
- `DECLARE_EVENT_CLASS(hfi1_trace_template)` captures the calling function name and a formatted varargs message using `__vstring()`.
- `__hfi1_trace_def(lvl)` declares `__hfi1_trace_<lvl>()` and defines a `hfi1_<lvl>` trace event from the template.
- `__hfi1_trace_fn(lvl)` defines the concrete varargs wrapper; the actual expansions are emitted in `trace.c`.
- Debug levels declared here include `AFFINITY`, `PKT`, `PROC`, `SDMA`, `LINKVERB`, `DEBUG`, `SNOOP`, `CNTR`, `PIO`, `DC8051`, `FIRMWARE`, `RCVCTRL`, `TID`, `MMU`, and `IOCTL`.
- `hfi1_cdbg(which, fmt, ...)` records a level-specific debug trace using `__func__`.
- `hfi1_dbg(fmt, ...)` is shorthand for `DEBUG`.
- `hfi1_dbg_early()` maps to `trace_printk()` only when `HFI1_EARLY_DBG` is defined.

## Control Flow

Driver code calls `hfi1_cdbg(LEVEL, fmt, ...)`. The macro expands to a level-specific `__hfi1_trace_LEVEL()` function. That function, defined in `trace.c`, packages varargs in `struct va_format` and invokes the generated trace event. The trace template stores the function name and formatted message and prints them as `(function) message`.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `struct va_format`, varargs handling, tracepoint string helpers, and compiler format checking through `__printf`.
- Depends on `trace.c` to expand `__hfi1_trace_fn()` for every level declared here.

## Integration Points

- Provides the backing trace interface for debug-style messages throughout the HFI1 driver.
- `tid_rdma.c` uses the TID/debug trace infrastructure indirectly through included trace headers.
- Debugfs or tracing users can enable individual `hfi1_<LEVEL>` events to filter by subsystem-like level.

## Risks

- Format strings are checked at the wrapper declaration, but runtime varargs mismatches in callers still risk malformed trace output.
- Long messages can produce poor console trace readability, as noted in the file comment.
- Adding a new debug level requires updating both this header and the `__hfi1_trace_fn()` list in `trace.c`.
- `HFI1_EARLY_DBG` should remain disabled in checked-in code because `trace_printk()` is not suitable for normal production paths.

## Test/Build Signals

- Build signals include a matching concrete function in `trace.c` for every `__hfi1_trace_def()` level.
- Runtime signals include correct function-name capture and level filtering for `hfi1_cdbg()` and `hfi1_dbg()` calls.
