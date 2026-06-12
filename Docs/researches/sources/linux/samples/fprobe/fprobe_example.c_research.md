# Research: sources/linux/samples/fprobe/fprobe_example.c

## Purpose

Kernel fprobe sample that instruments one or more symbols and logs entry/exit events, optional stack traces, and hit/miss counts.

## Important APIs and Data Structures

Uses `struct fprobe`, `register_fprobe()`, `register_fprobe_syms()`, `unregister_fprobe()`, entry/exit handlers, `stack_trace_save()`, `stack_trace_print()`, and module parameters `symbol`, `nosymbol`, `stackdump`, and `use_trace`.

## Control Flow

Init installs entry and exit handlers. A wildcard `symbol` uses filter registration with optional exclusion; a single symbol uses `register_fprobe_syms()` directly; comma-separated symbols are duplicated, split, and registered as an array. Handlers log the probed IP/return IP and optionally dump stacks. Exit unregisters and logs hit/miss counts.

## Dependencies

Depends on fprobe/ftrace support, kallsyms resolution for target symbols, stacktrace support, allocation helpers, and module parameter parsing.

## Integration Points

Built with `CONFIG_SAMPLE_FPROBE`; demonstrates fprobe as a higher-level function-entry/exit tracing interface compared with raw kprobes or ftrace ops.

## Risks

Instrumenting hot or recursive paths can flood logs; `trace_printk()` is explicitly debug-only; wildcard filters can match more functions than intended; stack dumps are expensive.

## Test and Build Signals

Build with fprobe support. Runtime signals are successful registration, logs when the target symbol such as `kernel_clone` runs, sensible `nhit`/`nmissed` values on unload, and no recursion warnings.
