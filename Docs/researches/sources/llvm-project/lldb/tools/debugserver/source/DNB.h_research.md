# Research: sources/llvm-project/lldb/tools/debugserver/source/DNB.h

## Purpose

`DNB.h` declares debugserver's public C/C++ API surface for the Debug Nub layer. It exposes process launch/attach/control, memory access, thread/register access, breakpoints, watchpoints, shared-library queries, profiling, platform queries, and initialization functions used by the remote protocol layer.

## Important APIs and Data Structures

- `DNBInitialize`, `DNBTerminate`, and `DNBSetArchitecture` initialize architecture plugins and select target architecture.
- Process APIs include `DNBProcessLaunch`, `DNBProcessAttach`, `DNBProcessAttachWait`, `DNBProcessResume`, `DNBProcessHalt`, `DNBProcessDetach`, `DNBProcessKill`, memory functions, event functions, and shared-library functions.
- Thread APIs include register access by id/name, register context save/restore, stop reason, genealogy, QoS, pthread/dispatch queue, and TSD helpers.
- Breakpoint/watchpoint APIs include `DNBBreakpointSet`, `DNBBreakpointClear`, `DNBWatchpointSet`, `DNBWatchpointClear`, and `DNBWatchpointGetNumSupportedHWP`.
- Types come from `DNBDefs.h`, `RNBContext`, `JSONGenerator`, Mach thread info, and LLDB's Darwin genealogy/thread-info helpers.

## Control Flow

This header has no executable control flow, but it defines the call graph contract. Consumers call launch/attach functions to create a tracked debuggee, then use `nub_process_t` handles with process, memory, thread, breakpoint, and event APIs. Many functions are marked `DNB_EXPORT` so they are visible outside the library boundary.

## Dependencies

The header depends on Mach CPU/thread headers, LLDB debugserver support headers, `RNBContext`, JSON generation, and Darwin-specific genealogy/thread info types. It also defines fallback CPU type constants for arm64 and arm64_32 if platform headers do not provide them.

## Integration Points

`RNBRemote` and other remote-protocol/debugserver layers use this header to drive the inferior. `DNB.cpp` implements the declarations primarily by delegating to `MachProcess`, `MachTask`, and architecture plugins. The register, breakpoint, and memory APIs map directly to gdb-remote packet behavior.

## Risks

This header is a broad ABI-style contract inside debugserver. Type or signature changes ripple through protocol handling and platform code. Many functions return sentinel values rather than rich errors, so callers must handle `INVALID_NUB_*`, `false`, `0`, and empty optionals carefully. Darwin-specific types make portability limited.

## Test and Build Signals

Signals include successful compilation of `DNB.cpp` and remote protocol code against this header, exported-symbol availability for `DNB_EXPORT` functions, launch/attach/resume tests passing through debugserver, register packet tests, memory read/write tests, breakpoint/watchpoint tests, and shared-library notification tests.
