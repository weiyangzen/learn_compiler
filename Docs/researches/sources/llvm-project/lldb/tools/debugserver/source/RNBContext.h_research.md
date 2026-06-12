# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBContext.h

## Purpose

This header declares `RNBContext`, the state container for debugserver's remote protocol session. It stores process identity, launch configuration, event synchronization state, stdio and working-directory paths, process-event text, detach policy, and ignored exception masks.

## Important APIs and Data Structures

- `IgnoredExceptions` is a `std::vector<exception_mask_t>`.
- `event_t` defines process, stdio, profile, packet-reader, and thread lifecycle event bits, grouped into `normal_event_bits`, `sticky_event_bits`, and `all_event_bits`.
- Process APIs include `ProcessID`, `HasValidProcessID`, `SetProcessID`, `GetProcessStopCount`, `SetProcessStopCount`, and `ProcessStateRunning`.
- `Events()` exposes the embedded `PThreadEvent`; helper methods expose all, normal, and sticky masks and string formatting.
- Launch configuration APIs manage arguments, environment entries, working directory, stdio paths, launch flavor, and launch status.
- `PushProcessEvent`, `GetProcessEvent`, `SetDetachOnError`, and `GetDetachOnError` manage protocol-level process state and detach behavior.
- Ignored exception APIs include `AddIgnoredException`, `AddDefaultIgnoredExceptions`, and `GetIgnoredExceptions`.
- Protected thread helpers manage the process-status watcher thread.

## Control Flow

The context begins with an invalid process ID, zero stop count, default launch flavor, no detach-on-error, and a `PThreadEvent` initialized with all known event bits as valid. Setting a process ID in the implementation starts or stops the process-status watcher. Launch and protocol code progressively fills argument, environment, stdio, and working-directory fields before or during process launch, then uses event bits to coordinate asynchronous state changes.

## Dependencies

The header depends on `DNBError.h`, `PThreadEvent.h`, `RNBDefs.h`, `<string>`, and `<vector>`. Through those headers and member types it depends on DNB nub types, launch flavor definitions, `exception_mask_t`, and pthread types.

## Integration Points

`RNBRemote` and related protocol code use `RNBContext` as their shared session state. The embedded `PThreadEvent` bridges background status and reader threads to the main command loop. Launch APIs integrate with inferior process creation, while ignored exception masks integrate with Mach exception handling policy.

## Risks

- `Events()` returns a mutable reference, so any caller can set/reset bits without enforcing normal versus sticky conventions.
- `GetSTDIN`, `GetSTDOUT`, `GetSTDERR`, and `GetWorkingDir` return mutable string references, bypassing validation.
- There are two working-directory concepts: `m_working_directory` with validation and `m_working_dir` exposed as a mutable path string, which can confuse callers.
- `m_pid_pthread` has no default initializer in the header, so it is meaningful only after successful thread creation.
- The context is non-copyable, which is appropriate for synchronization ownership but requires pointer/reference sharing.

## Test and Build Signals

Header build coverage requires all included DNB and pthread-related types to be available. API tests should validate initial defaults, event mask groupings, argument/environment indexing, process stop-count change reporting, stdio path null behavior, detach flag behavior, and ignored exception storage.
