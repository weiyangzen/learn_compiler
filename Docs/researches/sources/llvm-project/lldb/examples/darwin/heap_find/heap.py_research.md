# Research: sources/llvm-project/lldb/examples/darwin/heap_find/heap.py

## Purpose
This Python module installs LLDB commands for inspecting Darwin process memory from a stopped debug session. It searches heap allocations, thread stack ranges, loaded data segments, or writable VM regions for pointer values, C strings, Objective-C objects, and allocation ownership information. The module works by generating Objective-C++ expressions that execute inside the inferior, then post-processes the returned match records through the LLDB Python SB API.

## Important APIs/Data Structures
The command entry points are `ptr_refs`, `cstr_refs`, `malloc_info`, `objc_refs`, and `find_variable`, registered by `__lldb_init_module`. Shared option construction is centralized in `add_common_options`, with command-specific parsers from `get_ptr_refs_options`, `get_cstr_refs_options`, `get_malloc_info_options`, and `get_objc_refs_options`.

`get_iterate_memory_expr` is the core expression generator. It emits C/Objective-C++ typedefs, callback scaffolding, malloc-zone enumeration, stack/segment enumeration, or `mach_vm_region_recurse` enumeration depending on options. Match records are represented in expression prefixes as `$malloc_match` with `addr`, `size`, `offset`, and `type`, and results are consumed through `lldb.value`.

Formatting and interpretation helpers include `type_flags_to_string`, `type_flags_to_description`, `get_member_types_for_offset`, `find_variable_containing_address`, `find_frame_for_stack_address`, and `display_match_results`. Stack logging support is implemented by `dump_stack_history_entries` and `dump_stack_history_entry`, which call private Darwin stack logging routines from evaluated expressions.

## Control Flow
Each LLDB command parses shell-like arguments with `shlex` and `optparse`, validates an active process and frame, then builds a search-specific expression. Pointer and C string searches define a callback baton that stores bounded matches, invoke `get_iterate_memory_expr`, and pass the expression to `display_match_results`. `malloc_info` searches for allocations containing supplied addresses, while `objc_refs` first evaluates Objective-C class expressions, builds a sorted class table in the inferior, and searches allocations whose `isa` matches the requested class or superclass chain.

`display_match_results` evaluates the expression with `SBExpressionOptions`, walks the returned null-terminated match array, applies offset/max-match filters, formats heap/stack/segment/VM-region descriptions, optionally dumps memory, and optionally asks for allocation stack history. For VM-region matches it can recursively re-run `malloc_info_impl` against normal heap/stack/segment sources to suppress less precise VM-region output when a more specific source exists.

## Dependencies
The module depends on LLDB's Python package, especially `SBExpressionOptions`, `SBCommandReturnObject`, `SBMemoryRegionInfo`, dynamic values, target/module/section APIs, and `lldb.utils.symbolication`. The evaluated code depends on Darwin/Mach APIs such as `mach_task_self`, `mach_vm_region_recurse`, malloc zone introspection, Objective-C runtime functions, and private stack logging functions like `__mach_stack_logging_get_frames`. It assumes expression evaluation supports Objective-C++ lambdas.

## Integration Points
The file is intended to be imported into LLDB, historically as `lldb.macosx.heap`, and registers user-visible LLDB commands with `command script add`. It integrates with the inferior through expression evaluation rather than by linking a helper library. It also overlaps conceptually with the companion `heap/heap_find.cpp` dylib, but this Python implementation embeds the helper logic into expressions and uses LLDB's Python result formatting.

## Risks
The implementation is Darwin-specific and relies on private malloc and stack-logging interfaces that may change across macOS versions. Generated expression strings interpolate user-provided C string and expression text, so quoting or special characters can break parsing or produce unintended evaluated code. Heap and VM scanning can be expensive, has fixed timeouts, and may run code in the target process. Some branches assume frames, sections, and variables are valid after a nearby lookup; for example stack description code uses `frame.GetVariables` after a conditional assignment path. Type/member deduction depends on debug info and dynamic type resolution, so output quality varies by target.

## Test/Build Signals
There is no standalone build target for this Python file. The practical validation signal is importing it in LLDB, confirming the five commands are installed, and running them against a stopped Darwin process with known heap strings, pointer references, Objective-C instances, and optionally `MallocStackLogging` enabled. Non-Darwin hosts should be treated as unsupported for functional testing.
