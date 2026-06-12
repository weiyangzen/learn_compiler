# Research: sources/linux/drivers/android/binder/rust_binder_events.h

## Purpose
This header declares the tracepoint schema for the Rust Binder driver. It defines event payloads and formatting for ioctl activity, wait states, transactions, file-descriptor transfer, and Binder command/return decoding.

## Important APIs/Data Structures
- `TRACE_EVENT(binder_ioctl)`, `binder_wait_for_work`, `binder_transaction`, `binder_transaction_received`, `binder_transaction_fd_send`, `binder_transaction_fd_recv`, `binder_command`, `binder_return`.
- `DECLARE_EVENT_CLASS(binder_function_return_class)` with derived events `binder_ioctl_done`, `binder_read_done`, and `binder_write_done`.
- Uses accessors from `rust_binder.h` to extract fields from opaque Rust objects.

## Control Flow
The file is declarative: each `TRACE_EVENT` defines the arguments captured at trace time, the fields stored in the ring buffer, the assignment logic, and the final printk-style formatting. Transaction events are the richest path, dereferencing opaque Rust transaction/process/node handles to emit debug IDs, destination process/thread, flags, and code.

## Dependencies
- Depends on the Linux tracepoint infrastructure and on `rust_binder.h` accessors plus the string arrays defined in `rust_binder_events.c`.
- Included once for declaration and once with `CREATE_TRACE_POINTS` for instantiation.

## Integration Points
- Feeds kernel tracing for Binder performance and correctness debugging.
- Aligns with Rust-side calls such as `trace_ioctl`, `trace_ioctl_done`, and transaction tracing from other module files.

## Risks
- The transaction event reads through layout-derived opaque pointers; stale offsets or null-handling mistakes would break tracing.
- Command/return string lookup assumes the arrays cover the `_IOC_NR` values in use; new Binder protocol codes need synchronized updates.

## Test/Build Signals
- Build signals are successful preprocessing of the tracepoint macros and successful inclusion of `<trace/define_trace.h>`.
- Runtime validation is coherent trace output during Binder ioctls, transaction send/receive, and fd transfer paths.
