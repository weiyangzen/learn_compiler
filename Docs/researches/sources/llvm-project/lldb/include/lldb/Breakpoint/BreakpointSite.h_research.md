# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointSite.h

## Purpose
Declares the process-owned physical breakpoint site inserted into or managed for the inferior. A site may represent software, hardware, or externally managed breakpoints and can serve multiple logical breakpoint locations.

## Important APIs/Data Structures
`BreakpointSite` derives from `StoppointSite`. It defines `Type` (`eSoftware`, `eHardware`, `eExternal`), site/constituent IDs, saved and trap opcode buffers, enabled/type state, constituent `BreakpointLocationCollection`, and a mutex. APIs manage trap/saved opcode bytes, range intersection, `ShouldStop`, constituent add/remove/copy/access, thread validation, user-breakpoint checks, descriptions, suggested stack frame, internal/hardware queries, and type setting.

## Control Flow
`Process` creates a site for a resolved location and inserts hardware or software traps. Additional locations at the same address become constituents. When the process stops at the site, `ShouldStop` asks all valid constituent locations and returns the collected stopping locations.

## Dependencies
Depends on `BreakpointLocationCollection`, `StoppointSite`, `LLDBAssert`, `UserID`, mutexes, and process/thread/stop-info friends.

## Integration Points
Owned by `Process`, referenced by `BreakpointLocation`, and consumed by `StopInfoBreakpoint`. Memory read/write code uses opcode buffers and range intersection to handle trap bytes.

## Risks
Shared sites must not double-count hits or run callbacks incorrectly. Software trap opcode size is fixed to the local buffer capacity, so architecture-specific trap bytes must fit. Thread filtering must hide irrelevant breakpoint hits cleanly.

## Test/Build Signals
Signals include physical breakpoint insertion/removal tests, overlapping breakpoint tests, hardware breakpoint tests, thread-specific stop tests, and disassembly/memory reads around software breakpoints.
