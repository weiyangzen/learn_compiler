# Research: sources/linux/fs/smb/client/trace.c

## Purpose
`trace.c` instantiates the CIFS/SMB client tracepoints. It includes the tracepoint definitions with `CREATE_TRACE_POINTS` exactly once so the trace events declared in `trace.h` have storage and can be linked by the rest of the SMB client.

## Important APIs/Data Structures
- `#define CREATE_TRACE_POINTS` before including `trace.h` is the key mechanism.
- Included headers are `cifsglob.h`, `cifs_spnego.h`, and `trace.h`.
- There are no functions or runtime data structures defined directly in this file.

## Control Flow
There is no executable control flow. Compile-time inclusion of `trace.h` with `CREATE_TRACE_POINTS` expands tracepoint declarations into definitions.

## Dependencies
- Tracepoint definitions in `trace.h`.
- CIFS global and SPNEGO types required by trace event field declarations.
- Kernel tracepoint build infrastructure.

## Integration Points
- Files such as `smb2pdu.c`, `smb2transport.c`, and `smbdirect.c` call `trace_smb3_*` events that are instantiated by this file.
- The object must be linked into the CIFS module once; multiple instantiations of the same tracepoints would cause duplicate symbols.

## Risks
- Removing or moving `CREATE_TRACE_POINTS` can break tracepoint linkage.
- Adding executable logic here would mix tracepoint instantiation with behavior and make initialization ordering harder to reason about.
- Header dependency changes in `trace.h` may require adjusting the includes here so trace event types remain visible.

## Test/Build Signals
- A successful module build with tracepoints enabled is the primary signal.
- Runtime signal is that SMB client trace events are visible through ftrace/perf tooling and can be enabled without unresolved symbols.
- Linker errors for duplicate or missing tracepoint symbols point directly to this file or another translation unit incorrectly defining `CREATE_TRACE_POINTS`.
