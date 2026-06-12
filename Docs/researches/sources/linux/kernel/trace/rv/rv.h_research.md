# Research: sources/linux/kernel/trace/rv/rv.h

## Purpose
Defines the private RV tracefs interface state and shared declarations used by `rv.c` and `rv_reactors.c`.

## Important APIs/Data Structures
- `struct rv_interface` stores the root RV tracefs dentry and the monitors subdirectory.
- `RV_MODE_WRITE`, `RV_MODE_READ`, `rv_create_dir`, `rv_create_file`, and `rv_remove` alias the tracing filesystem helpers used by the RV code.
- `rv_interface_lock`, `rv_monitors_list`, monitor enable/disable helpers, container/nesting helpers, and reactor-population functions are declared here.
- `MAX_RV_MONITOR_NAME_SIZE` and `MAX_RV_REACTOR_NAME_SIZE` bound tracefs command buffers and registration names.

## Control Flow
- The header has no runtime control flow, but it centralizes the operations that build and tear down RV tracefs files.
- When reactors are disabled in Kconfig, inline stubs make monitor directory creation independent of reactor support.

## Dependencies
- Includes the trace core header, tracefs declarations, Linux mutex support, and public RV monitor/reactor definitions.

## Integration Points
- Included by `rv.c` for monitor registration and by `rv_reactors.c` for reactor registration and tracefs population.
- The `DEFINE_FREE(rv_remove, ...)` wrapper supports scoped cleanup of tracefs dentries during setup failures.

## Risks
- Name-size constants must match buffer sizing in tracefs write handlers.
- The tracefs aliases mean error handling must follow tracefs dentry semantics.

## Test/Build Signals
- Build signal is successful compilation both with and without `CONFIG_RV_REACTORS`.
- Runtime signal is creation of `/sys/kernel/tracing/rv` and monitor subdirectories without leaking dentries on setup failure.
