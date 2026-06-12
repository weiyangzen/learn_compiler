# Research: sources/llvm-project/lldb/examples/python/crashlog.py

## Purpose
This module symbolicates Darwin crash logs and can also load a crash report as an interactive LLDB scripted process. It supports JSON and legacy text crash logs, resolves binary images and dSYMs, prints symbolicated backtraces with optional source and disassembly context, and registers LLDB commands for crashlog symbolication and crashlog export.

## Important APIs/Data Structures
`CrashLog` subclasses `lldb.utils.symbolication.Symbolicator` and owns parsed process metadata, images, threads, backtraces, exception data, and target state. Nested `Thread`, `Frame`, and `DarwinImage` classes model crash-log threads, stack frames, and binary images. `DarwinImage` extends `symbolication.Image` with Darwin UUID/dSYM discovery, `dsymForUUID`, `dwarfdump`, Spotlight fallback, and source remapping diagnostics.

Parser infrastructure is split between `CrashLogParser`, `JSONCrashLogParser`, and `TextCrashLogParser`. `CrashLogOptionParser` and `CreateSymbolicateCrashLogOptions` define the CLI/LLDB command surface. `Symbolicate`, `SymbolicateCrashLogs`, `SymbolicateCrashLog`, `load_crashlog_in_scripted_process`, and `save_crashlog` are the main command and execution entry points. `CrashLogLoadingMode` controls batch versus interactive behavior.

## Control Flow
Startup first imports `lldb`, falling back to `xcrun lldb -P` or `lldb -P` to find the Python module. `SymbolicateCrashLogs` parses options, preserves legacy batch/interactive flags, optionally re-execs under LLDB for interactive mode, and processes each report. `CrashLogParser.create` tries JSON parsing first and otherwise uses the text parser.

JSON parsing reads process info, images, main image, threads, app-specific backtraces, last-exception backtraces, errors, and crash reason from structured keys. Text parsing is state-machine based: normal metadata, thread frames, images, thread registers, system profile, and instruction stream modes are selected by line prefixes and regexes. After parsing, batch symbolication creates a target, loads relevant images, symbolicates frames, and prints registers/errors. Interactive mode creates or finds a target, imports `crashlog_scripted_process`, packages parsed crash-log state in `SBStructuredData`, launches a `ScriptedProcess`, and optionally runs status/backtrace commands.

## Dependencies
The module depends on LLDB Python APIs, `lldb.utils.symbolication`, scripted-process register definitions (`INTEL64_GPR`, `ARM64_GPR`), and many standard modules including `argparse`, `concurrent.futures`, `plistlib`, `subprocess`, `uuid`, and `threading`. Darwin symbol discovery depends on tools and services such as `dsymForUUID`, `dwarfdump`, `mdfind`, Xcode's `xcrun`, and dSYM bundle conventions.

## Integration Points
When imported into LLDB, `__lldb_init_module` installs `crashlog` and `save_crashlog`. As a standalone script, `__main__` creates an `SBDebugger` and calls `SymbolicateCrashLogs`; interactive mode may re-exec under LLDB. The module integrates with LLDB targets, modules, source manager, disassembler, command interpreter, and scripted-process plugin.

## Risks
Crash-log formats vary by OS release, so regex-based text parsing and JSON key assumptions can fail. Symbol resolution depends on local binaries, dSYMs, Spotlight metadata, and external tools; missing or mismatched UUIDs degrade results. Parallel image loading requires thread-safe use of symbolication and filesystem helpers, with a `NO_PARALLEL_IMG_LOADING` escape hatch. Interactive mode depends on `lldb.macosx.crashlog_scripted_process` being importable. Batch and interactive defaults differ, and the option defaults for `--crashed-only`/`--no-crashed-only` are easy to misread.

## Test/Build Signals
There is no build step. Validation should cover importing in LLDB, `crashlog --help`, batch symbolication of JSON and text crash reports, `--images`, crashed-only versus all-thread output, source/disassembly options, missing-symbol diagnostics, interactive scripted-process loading, and `save_crashlog` against a live stopped target.
