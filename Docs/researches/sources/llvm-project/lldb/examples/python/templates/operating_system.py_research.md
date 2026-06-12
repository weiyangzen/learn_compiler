# Research: sources/llvm-project/lldb/examples/python/templates/operating_system.py

## Purpose
`templates/operating_system.py` is a modern abstract template for LLDB Python operating-system thread plugins. It documents the thread-info dictionary contract and provides a base class that inherits from `lldb.plugins.scripted_process.ScriptedThread`.

## Important APIs and Data Structures
`OperatingSystem` extends `ScriptedThread`. Its constructor calls the superclass with the process and no args, initializes `registers` from `self.register_info`, and creates an empty `threads` list. The documented `thread_info` dictionary requires `tid`, `state`, and `stop_reason`; optional keys include `name`, `queue`, `core`, and `register_data_addr`.

Abstract methods are `get_thread_info()` and `get_register_data(tid)`. `create_thread(tid, context)` returns `None` by default and is meant for lazy thread creation through `SBProcess.CreateOSPluginThread`. `get_register_context()` and `get_stop_reason()` are stubs.

## Control Flow
LLDB instantiates the class after a process is valid and stopped. Subclasses provide the OS thread list on stops and raw register bytes when LLDB unwinds or displays a synthetic thread. Lazy creation can be implemented by overriding `create_thread()`.

## Dependencies
The template imports `abstractmethod`, `lldb`, `struct`, and `ScriptedThread`. `struct` is not used in the base class but is commonly needed by subclasses to pack register data.

## Integration Points
This file bridges LLDB's scripted-process/thread plugin API and user-provided OS-thread models. It depends on the `ScriptedThread` base to supply register metadata and process association.

## Risks
The class is incomplete by design. `get_register_context()` and `get_stop_reason()` are pass-through stubs, so subclasses may need to implement them depending on the plugin path. Returning malformed thread dictionaries or register blobs will surface as LLDB thread/register failures. The constructor assumes `self.register_info` exists on `ScriptedThread`.

## Test/Build Signals
No tests are included. Validation requires a concrete subclass loaded in LLDB, a stopped process, visible synthetic threads, and successful register reads/unwinds for each synthetic TID.
