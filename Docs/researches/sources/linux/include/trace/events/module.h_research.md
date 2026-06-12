# Research: sources/linux/include/trace/events/module.h

## Purpose
`module.h` defines module loader tracepoints for load/free, reference count get/put, and module request operations.

## Important APIs/data structures
- `TRACE_SYSTEM` is `module`.
- Trace events: `module_load`, `module_free`, `module_request`, `module_get`, `module_put`
- Event classes/templates: `module_refcnt`
- Events capture module name, taints, instruction pointer, refcount, wait flag, and requested module name.

## Control flow
Module code emits load/free during lifecycle, get/put as references change, and request when code asks modprobe/kmod for a module.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; relies on `struct module` fields and module loader request data.

## Integration points
Used by module lifecycle diagnostics, dependency tracking, and debugging unexpected autoload or refcount behavior.

## Risks
Instruction pointer fields need symbolization; refcount events can be frequent and module request names may reflect user-triggered input.

## Test/build signals
Build validates module tracepoint users; runtime signal is `events/module/*` while loading/unloading modules or triggering autoload.
