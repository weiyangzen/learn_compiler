# Research: sources/llvm-project/lldb/examples/summaries/cocoa/Class.py

## Purpose

`Class.py` provides a compact LLDB summary formatter for Objective-C `Class` values. It resolves an isa/class pointer to a class name.

## Important APIs and Data Structures

- `Class_Summary(valobj, dict)` is the sole provider function.
- It uses `ObjCRuntime.runtime_from_isa(valobj)` to select an Objective-C runtime implementation.
- It calls `runtime.read_class_data()` and returns `class_data.class_name()`.

## Control Flow

The formatter receives an LLDB value object representing a class pointer, asks Objective-C runtime utilities to interpret it, validates the runtime and class data, and either returns a class name or `<error: unknown Class>`.

## Dependencies

The file depends on `lldb`, `lldb.runtime.objc.objc_runtime`, and `lldb.formatters.Logger`. The meaningful behavior is provided by LLDB's Objective-C runtime support.

## Integration Points

This function can be registered as a type summary for Objective-C `Class`. It is part of the same formatter set as the other Cocoa summaries but does not include its own `__lldb_init_module()` registration in this file.

## Risks

Invalid isa values, unsupported Objective-C runtimes, stripped runtime metadata, or corrupted class structures all produce the generic error. Without module-level registration, users must add the formatter manually or through another registration script.

## Test/Build Signals

Signals include importing the module, manually registering `Class_Summary`, seeing known Objective-C class names for valid class pointers, and getting `<error: unknown Class>` for null or invalid values without exceptions.
