# Research: sources/llvm-project/lldb/examples/python/crashlog_scripted_process.py

## Purpose
This file adapts parsed Darwin crash logs into LLDB's scripted process/thread plugin model. It lets LLDB present a crash report as a stopped process with threads, register contexts, loaded images, stop reasons, and crash metadata even though there is no live inferior memory to read.

## Important APIs/Data Structures
`CrashLogScriptedProcess` subclasses `lldb.plugins.scripted_process.ScriptedProcess`. It consumes an `SBStructuredData` argument map with `file_path`, `crashlog`, `load_all_images`, `crashed_only`, and `no_parallel_image_loading`. The inner `CrashLogOptions` object mirrors options expected by `CrashLog.load_images`.

`CrashLogScriptedThread` subclasses `ScriptedThread` and wraps one crash-log thread object. It builds `register_ctx` from LLDB register metadata, exposes thread state/stop reason, and returns packed 64-bit register values from `get_register_context`.

`resolve_stackframes(thread, addr_mask, target)` is the key stack conversion helper. It filters inline/duplicate frames, masks PCs, adjusts return addresses by subtracting one from non-first concrete frames, validates them through `SBAddress.SetLoadAddress`, and returns frame dictionaries consumed by the scripted-thread interface.

## Control Flow
Construction validates the target and structured inputs, stores options, retrieves the generic crash-log object, initializes defaults, and calls `parse_crashlog`. `parse_crashlog` derives PID, address mask, crashed-thread index, exception data, Application Specific Information/Backtrace metadata, and creates one `CrashLogScriptedThread` per ordinary crash-log thread.

Thread construction records crash-log identity fields, detects whether it is the crashed thread, and eagerly calls `create_stackframes`. `create_stackframes` only returns frames for the crashed thread by default unless `load_all_images` is enabled. Runtime callbacks then expose always-stopped/alive process state, loaded images on demand, thread stop state, stop reason, packed registers, and extended crashed-thread info.

## Dependencies
The module depends on LLDB's Python API, `ScriptedProcess`, `ScriptedThread`, and `lldb.macosx.crashlog.CrashLog`/`CrashLogParser` object shapes. Standard dependencies are `struct` for register packing and crash-log field handling via generic Python attributes. It assumes crash-log threads provide `index`, `id`, `name`, `queue`, `registers`, and `frames` with `pc`/`inlined` fields.

## Integration Points
The main integration point is LLDB's scripted process plugin loader, which instantiates `CrashLogScriptedProcess` with an execution context and structured data. `get_scripted_thread_plugin` returns the fully qualified scripted-thread class name for LLDB. `get_loaded_images` delegates image loading back to the crash-log parser, and `get_process_metadata` exposes crash-log metadata to LLDB UI/commands.

## Risks
The constructor returns early on invalid input without explicitly setting an error, so failures may be silent from the caller's perspective. `get_register_context` packs every register as a native unsigned 64-bit value, which may not match all architectures or register widths. Stack-frame reconstruction depends on crash-log frame fields and address validity in the current target; missing modules or mismatched address masks can drop frames. No memory is available, so consumers expecting `read_memory_at_address` to work will get empty `SBData`.

## Test/Build Signals
There are no local tests in this file. Useful validation requires importing it into LLDB with the scripted process infrastructure and a real parsed crash log, then checking `process status`, thread lists, register reads, image loading, and stack frames. Static import also depends on LLDB's bundled `lldb.macosx.crashlog` package being available.
