# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/GenealogySPI.h

## Purpose
`GenealogySPI.h` locally declares the private Darwin os_activity and os_trace SPI types needed by `Genealogy.cpp`. It provides enough structure layout and constants for debugserver to compile against dynamically resolved runtime symbols.

## Important APIs and Data Structures
- Opaque typedefs for activity process lists, activity lists, trace message lists, watches, and activity ids.
- `os_activity_breadcrumb_s` describes breadcrumb id, activity id, timestamp, and name.
- `os_trace_message_s` describes trace id, thread, timestamp, payload, image UUID/path, format, and binary buffer fields.
- `os_activity_process_s` describes child processes, messages, activities, breadcrumbs, process id, image identity, and pid.
- `os_activity_entry_s` describes activity start, id, parent, names, reason, and messages.
- Diagnostic and watch flag enums define bit masks passed to SPI calls.
- Trace type macros identify release, debug, error, and fault messages.
- Block typedefs define callback signatures for watches and diagnostics.

## Control Flow
This header has no executable flow. It defines the ABI-facing shapes that `Genealogy.cpp` expects when iterating activity diagnostics and trace messages.

## Dependencies
The header includes `<xpc/xpc.h>` and uses XPC object references, block syntax, `pid_t`, fixed-width integer types, and size types from platform headers.

## Integration Points
`Genealogy.h` includes this file to type its function pointers and data structures. `Genealogy.cpp` passes these types to dynamically resolved SPI functions from the running OS.

## Risks
- These are private SPI declarations; layout or semantics may drift across OS versions.
- Structures include raw pointers to memory owned by the diagnostic subsystem.
- The `__unsafe_unretained` XPC payload field signals non-owning lifetime assumptions.
- Because functions are resolved by `dlsym`, the compiler cannot verify the runtime signatures.

## Test and Build Signals
Build signals include successful compilation with blocks and XPC headers. Runtime validation should exercise symbol availability and sanity-check returned structure fields on supported Darwin versions.
