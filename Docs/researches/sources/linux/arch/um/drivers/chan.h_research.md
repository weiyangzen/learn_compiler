# Research: sources/linux/arch/um/drivers/chan.h

## Purpose
Kernel-side channel abstraction header for UML console and serial endpoints.

## Important APIs/data structures
The central data structure is `struct chan`, which couples a `struct line`, open file descriptors, role flags (`primary`, `input`, `output`), and a `struct chan_ops` implementation. Exported helpers include `parse_chan_pair`, `enable_chan`, `close_chan`, `write_chan`, and `chan_config_string`.

## Control flow
Callers create and parse channels through `parse_chan_pair`, activate them through `enable_chan`, then use `write_chan`, `console_write_chan`, and `chan_interrupt` during steady-state I/O.

## Dependencies
Depends on `chan_user.h` for the backend vtable and on `line.h` for the owning TTY-line state.

## Integration points
Included directly by `chan_kern.c`, `ssl.c`, and `stdio_console.c`. It is the shared contract between the generic line discipline code and each channel backend.

## Risks
The split between `fd_in` and `fd_out` is subtle and tied to time-travel blocking semantics. Any flag layout change can break IRQ registration, hangup handling, or configuration-string reporting.

## Test/build signals
Build signals are straightforward header consumers compiling cleanly. Runtime signals are correct channel parsing, IRQ setup, and console/serial attachment behavior.
