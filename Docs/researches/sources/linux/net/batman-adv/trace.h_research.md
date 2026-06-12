# Research: sources/linux/net/batman-adv/trace.h

## Purpose

`trace.h` declares the batman-adv tracepoint interface, currently centered on the `batadv_dbg` event. It also provides a no-op fallback when batman-adv tracing is disabled, allowing debug call sites to compile without conditional logic.

## Important APIs/data structures

The main API is `TRACE_EVENT(batadv_dbg, ...)`. Its prototype accepts `struct batadv_priv *` and `struct va_format *`. The trace payload stores the mesh device name, driver/module name, and formatted message. With tracing disabled, the header redefines `TRACE_EVENT` so calls become static inline dummy functions named `trace_<event>`.

The header also sets `TRACE_SYSTEM` to `batadv`, `TRACE_INCLUDE_PATH` to `.`, and `TRACE_INCLUDE_FILE` to `trace`, then includes `<trace/define_trace.h>` outside the include guard as required by kernel tracepoint conventions.

## Control flow

When `CONFIG_BATMAN_ADV_TRACING` is enabled, including this header declares the trace event, and including it from `trace.c` with `CREATE_TRACE_POINTS` creates the tracepoint definitions. When tracing is disabled, the same call sites compile to empty inline functions. At runtime, the trace event formats debug messages as driver, device, and message strings.

## Dependencies

The header depends on `main.h`, Linux netdevice, percpu, printk, and tracepoint headers. It relies on kernel trace macro conventions, including `TRACE_HEADER_MULTI_READ` behavior and the final `define_trace.h` include outside normal header protection.

## Integration points

Logging code can emit debug messages through the generated `trace_batadv_dbg()` hook. `trace.c` is the instantiation unit. The event name appears under the `batadv` trace system for userspace tracing tools.

## Risks

Trace headers are macro-sensitive. Moving the `define_trace.h` include inside the guard, changing include path/file names, or altering the disabled-tracing fallback can break either generated tracepoint definitions or no-tracing builds. The event dereferences `bat_priv->mesh_iface->name`, so call sites must provide a valid mesh private context.

## Test/build signals

Build signals should cover tracing enabled and disabled. Runtime signals include the presence of the `batadv_dbg` trace event, correct device and driver fields, and no change in behavior when tracing is disabled because the fallback should erase trace calls.
