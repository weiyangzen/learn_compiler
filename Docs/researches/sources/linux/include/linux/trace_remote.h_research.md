# Research: sources/linux/include/linux/trace_remote.h

## Purpose
This header declares the trace-remote interface that lets tracefs control and expose a tracing buffer owned by an external or remote provider.

## Important APIs/data structures
- `struct trace_remote_callbacks` contains provider hooks for initialization, buffer load/unload, tracing enablement, reader-page swapping, per-CPU reset, and event enablement.
- `trace_remote_register()` registers a named remote trace instance and its event table.
- `trace_remote_alloc_buffer()` and `trace_remote_free_buffer()` manage remote buffer descriptors.

## Control flow
A remote provider registers callbacks, tracefs initializes its directory, loads or unloads a trace buffer, toggles tracing, swaps reader pages for CPUs, resets CPU buffers, and enables or disables individual remote events by id.

## Dependencies
The header includes dentry, ring-buffer, and remote-event declarations. It depends on tracefs and ring-buffer implementations outside this file.

## Integration points
It integrates remote tracing producers with tracefs user controls, ring-buffer page exchange, CPU masks, and `struct remote_event` descriptions.

## Risks
Callback implementations must handle tracefs lifetime, CPU hotplug-like buffer state, and concurrent enable/reset operations. Reader-page swapping and buffer sizing are sensitive to descriptor correctness.

## Test/build signals
Build signals include providers compiling against the callback contract. Runtime signals include successful registration, tracefs directory creation, buffer allocation/free, event toggling, per-CPU reset, and stable reads from remote buffers.
