# Research: sources/linux/samples/hw_breakpoint/data_breakpoint.c

## Purpose

Hardware breakpoint sample module that watches writes to a kernel symbol and dumps a stack when the data changes.

## Important APIs and Data Structures

Uses `module_param_string(ksym, ...)`, `__symbol_get()`, `hw_breakpoint_init()`, `register_wide_hw_breakpoint()`, `unregister_wide_hw_breakpoint()`, `struct perf_event_attr`, and a perf breakpoint handler.

## Control Flow

Init resolves the configured symbol, initializes a write breakpoint over four bytes at that address, and registers a wide per-CPU hardware breakpoint. The handler logs the symbol change and dumps the stack. Exit unregisters the breakpoint and releases the symbol when module unload support is enabled.

## Dependencies

Depends on kallsyms/module symbol access, perf hardware breakpoint infrastructure, architecture hardware watchpoint support, and stack dumping.

## Integration Points

Built with `CONFIG_SAMPLE_HW_BREAKPOINT`; run as `insmod data_breakpoint.ko ksym=<name>` to observe writes to kernel data.

## Risks

Only a four-byte write watch is configured regardless of symbol size; hardware breakpoint resources are limited; watching hot variables like `jiffies` can flood logs; `__symbol_get()` only resolves exported symbols.

## Test and Build Signals

Build with hardware breakpoint support. Runtime signals are successful registration, handler logs on writes, missed-resource errors handled cleanly, and unregister logs on unload.
