# Research: sources/gcc/libgm2/libm2pim/UnixArgs.cc

## Purpose
This file preserves the process argument and environment vectors for Modula-2 code. It acts as a tiny stateful bridge from the program startup hooks into later runtime queries.

## Important APIs/Data Structures
The exported query APIs are `GetArgC`, `GetArgV`, and `GetEnvV`. The backing state is three file-local statics: `UnixArgs_ArgC`, `UnixArgs_ArgV`, and `UnixArgs_EnvV`. Lifecycle integration uses the gm2 module hooks `M2EXPORT(init)`, `M2EXPORT(fini)`, `M2EXPORT(dep)`, and constructor-based registration.

## Control Flow
The entire control flow is initialization-driven. When gm2 invokes `M2EXPORT(init)` with `argc`, `argv`, and `envp`, the file caches those pointers in the static variables. Every later getter is a direct return of that cached state. `fini` and `dep` are defined but intentionally empty.

## Dependencies
The implementation only depends on `config.h` and `m2rts.h`. It assumes the gm2 runtime will call the module initializer with valid startup vectors before Modula-2 code queries them.

## Integration Points
This module is an integration point between executable startup and any Modula-2 code that needs command-line or environment access. Registration via `m2pim_M2RTS_RegisterModule("UnixArgs", ...)` is what places it into the runtime module initialization sequence.

## Risks
The file keeps raw pointers into the process startup arrays rather than copying them, so it depends on the process lifetime semantics of `argv` and `envp`. There is no synchronization if multiple threads query during initialization, though typical startup ordering likely avoids that. If the runtime fails to call `init`, the getters return uninitialized static state.

## Test/Build Signals
The main signal of correctness is that `M2EXPORT(init)` runs before any getter use and the getters return the same `argc`/`argv`/`envp` seen at startup. There are no file-local tests or validation checks. Successful module registration and linkage into `libm2pim` are the only build signals encoded in the source.
