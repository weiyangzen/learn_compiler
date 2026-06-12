# Research: sources/llvm-project/lldb/examples/python/templates/scripted_platform.py

## Purpose
`templates/scripted_platform.py` defines an abstract base class for LLDB scripted platforms. A scripted platform supplies process discovery and lifecycle operations such as attach, launch, and kill.

## Important APIs and Data Structures
`ScriptedPlatform` is an `ABCMeta` class with class attribute `processes = None`. Abstract methods are `__init__(exe_ctx, args)`, `list_processes()`, `attach_to_process(attach_info)`, `launch_process(launch_info)`, and `kill_process(pid)`. `get_process_info(pid)` is a non-abstract stub intended to return the dictionary for one process.

The documented process dictionary is keyed by PID and contains at least `name`, `arch`, and `pid`; optional keys include `parent_pid`, `uid`, and `gid`.

## Control Flow
LLDB constructs a subclass with an `SBExecutionContext` and `SBStructuredData` arguments. LLDB can then ask for available processes, query one process, attach to an existing process, launch a new one, or kill by PID. Subclasses are responsible for maintaining any `processes` state.

## Dependencies
The template imports `ABCMeta`, `abstractmethod`, and `lldb`. It references `SBAttachInfo`, `SBLaunchInfo`, `SBExecutionContext`, `SBStructuredData`, and `SBError` in method contracts.

## Integration Points
This is a contract for LLDB's scripted platform plugin mechanism. It is the Python side of platform process enumeration and control and must return data shaped for LLDB's platform/process APIs.

## Risks
The base constructor assigns `processes = []` to a local variable rather than `self.processes`, so subclasses should explicitly initialize their own state. `get_process_info()` is a stub even though callers may expect it. Incorrect process dictionaries or `SBError` results will make platform commands misleading.

## Test/Build Signals
No tests are present. A concrete platform should be validated by listing processes, querying a PID, attaching, launching, killing, and checking that failures return meaningful `SBError` objects.
