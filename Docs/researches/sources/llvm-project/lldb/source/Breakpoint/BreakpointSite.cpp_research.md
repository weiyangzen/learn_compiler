# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointSite.cpp

## Purpose
This file implements process-level breakpoint sites: concrete trap locations installed in the inferior and shared by one or more logical breakpoint locations at the same address.

## Important APIs/Data Structures
`BreakpointSite` derives from `StoppointSite`. It owns a `BreakpointLocationCollection` named `m_constituents`, recursive mutex protection, saved and trap opcode buffers, a site type, enabled state, and the site hit counter inherited from `StoppointSite`. `GetNextID` provides monotonically increasing process-local site IDs.

## Control Flow
Construction creates a disabled site and adds the first constituent location. Destruction clears the back-reference from each constituent. `ShouldStop` increments the site hit count, copies constituents under lock, then delegates stop decisions to the copy to avoid holding the mutex during callbacks. The rest of the file manages constituents, descriptions, opcode buffers, enable state, thread validity, user-breakpoint detection, hit-count propagation, and range intersection for software breakpoint opcodes.

## Dependencies
It depends on `Breakpoint`, `BreakpointLocation`, `BreakpointLocationCollection`, `Thread`, `StoppointCallbackContext`, `Stream`, and low-level address/opcode utilities.

## Integration Points
Process plugins install and remove these sites when resolving breakpoints to load addresses. Stop handling uses `ShouldStop`, thread filtering uses `ValidForThisThread`, and memory read/write code can use `IntersectsRange` to account for software breakpoint opcode replacement.

## Risks
`GetNextID` uses a static counter without explicit synchronization, so construction concurrency assumptions matter. Constituent callbacks can be reentrant, which explains the copy-before-callback pattern. `IntersectsRange` asserts software breakpoint type and can overflow if address plus size wraps. Opcode buffers require exact byte-size handling by process subclasses.

## Test/Build Signals
This file is built into `lldbBreakpoint`. Relevant tests include multiple breakpoints sharing one address, breakpoint removal clearing site links, thread-specific breakpoints, software breakpoint memory reads across trap bytes, hit-count propagation, and hardware versus software site descriptions.
