# Research: sources/llvm-project/lldb/examples/summaries/cocoa/objc_runtime.py

## Purpose
This module is the Objective-C runtime inspection layer used by Cocoa LLDB summary providers. It validates object pointers, reads ISA/class metadata, handles tagged pointers and special invalid-object cases, and exposes architecture/OS-dependent layout parameters.

## Important APIs and Data Structures
Core classes include `Utilities`, `RoT_Data`, `RwT_Data`, `Class_Data_V2`, `Class_Data_V1`, `TaggedClass_Data`, `InvalidClass_Data`, `Version`, `SystemParameters`, `ObjCRuntime`, and special-description classes for invalid pointers, invalid ISA, and zombie objects. Important methods include `prepare_class_detection`, `runtime_version`, `runtime_from_isa`, `read_isa`, `read_class_data`, `class_name`, `is_valid`, `is_tagged`, `is_kvo`, `is_cftype`, and `instance_size`.

## Control Flow
Formatter entry points construct `ObjCRuntime` with an object `SBValue`. The runtime builds `SystemParameters`, detects pointer size, architecture, OS version, and runtime version, validates the object address, then reads ISA data. Runtime version selects V1 or V2 class metadata readers; tagged pointers use a separate class data path. Provider code then asks the returned class data for names, superclass data, and layout traits.

## Dependencies
The module imports `lldb`, `lldb.formatters.cache`, `lldb.formatters.attrib_fromdict`, `functools`, and `lldb.formatters.Logger`. It depends heavily on LLDB process memory reads, target triple/architecture data, Objective-C ABI layouts, and private runtime symbols/layout conventions.

## Integration Points
`NSSet.py`, `NSURL.py`, and similar Cocoa summaries use this as their front door for object classification. It centralizes cache behavior, runtime metrics, tagged pointer support, and invalid-object messaging so individual formatters can focus on class-specific fields.

## Risks
This is layout-sensitive code. Incorrect runtime-version detection, ISA masking, pointer validation, or OS-version assumptions can corrupt all dependent Cocoa summaries. Tagged pointer encodings and private class layouts differ by platform and OS release. Because code runs during debugger display, exceptions should be contained and failures should degrade to readable invalid-state summaries.

## Test/Build Signals
Strong validation requires LLDB sessions against Objective-C programs on supported macOS/iOS runtime variants, including nil objects, valid heap objects, tagged pointers, KVO classes, CoreFoundation bridged objects, and zombie-like invalid data. Build signals are Python syntax/import checks plus formatter smoke tests that call `read_class_data` without uncaught exceptions.
