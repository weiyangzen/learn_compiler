# Research: sources/llvm-project/lldb/scripts/android/host_art_bt.py

## Purpose
This LLDB command script prettifies Android ART backtraces by combining LLDB native frame information with ART runtime stack visitor data. It produces Java-oriented frames for compiled, interpreted JNI, and interpreted Java execution paths while filtering uninteresting runtime frames.

## Important APIs/data structures
The main command is `host_art_bt(debugger, command, result, internal_dict)`. It builds `prettified_frames`, each a dictionary with `function`, `file`, and `line`. It uses LLDB SB APIs such as `GetSelectedTarget`, `GetProcess`, `GetSelectedThread`, `GetFrameAtIndex`, `EvaluateExpression`, `ReadCStringFromMemory`, `SBError`, symbols, modules, and line entries. `__lldb_init_module` registers the command with `command script add`.

## Control flow
The command walks selected-thread frames with `lldb_frame_index` and an independent ART `art_frame_index`. It detects compiled Java frames by `JIT(...)` module names, interpreted JNI frames by `art_quick_generic_jni_trampoline`, and interpreted Java frames by `art::interpreter::` symbols. For ART frames, it injects a C++ `GetStackVisitor`, evaluates ART methods, converts `art::PrettyMethod` strings from inferior memory, extracts file/line data when possible, skips matching ART/native trampoline frames, and appends normalized frame records. Other non-runtime frames are appended as-is.

## Dependencies
It imports `lldb`, `sys`, and `re`. It assumes an Android ART inferior with debug-visible C++ types and functions such as `StackVisitor`, `Thread::Current`, `art::PrettyMethod`, `GetMethod`, `GetDexPc`, and `GetLineNumFromDexPC`.

## Integration points
The script is loaded into LLDB through `command script import` and adds a `host_art_bt` command. It is intended for host-side ART debugging sessions, especially runs launched through ART test tooling and LLDB/GDB interpreter workflows.

## Risks
The script is tightly coupled to ART symbol names, C++ type names, runtime frame layouts, and exact function signatures. Many failures call `sys.exit(1)`, which is abrupt inside an LLDB scripting context. Expression evaluation can be slow or fail if debug info, runtime state, or selected frame context differs from expectations.

## Test/build signals
Useful validation is an LLDB session stopped in ART code where `host_art_bt` prints expected Java function/file/line triples and filters runtime frames. Breakages show as missing symbols, failed memory reads, expression evaluation errors, or incorrect frame skipping.
