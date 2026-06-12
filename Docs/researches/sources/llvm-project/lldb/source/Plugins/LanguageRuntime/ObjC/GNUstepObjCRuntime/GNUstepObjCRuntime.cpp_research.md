# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/GNUstepObjCRuntime/GNUstepObjCRuntime.cpp

## Purpose

This file implements LLDB's GNUstep/libobjc2 Objective-C runtime plugin. Compared with the Apple runtime, it is intentionally minimal: it detects GNUstep Objective-C runtimes, registers the plugin, provides basic dynamic-type eligibility and type-name fixup behavior, creates an exception throw resolver, and records the Objective-C runtime module.

## Important APIs/data structures

- `LLDB_PLUGIN_DEFINE(GNUstepObjCRuntime)` emits plugin boilerplate.
- `Initialize` and `Terminate` register/unregister plugin name `gnustep-objc-libobjc2`.
- `CanModuleBeGNUstepObjCLibrary` identifies candidate runtime libraries by platform: ELF `libobjc.so*` or Windows `objc.dll`.
- `ScanForGNUstepObjCLibraryCandidate` scans a `ModuleList` under its recursive mutex.
- `CreateInstance` validates language, process, non-Apple vendor, runtime-library candidate, and mandatory symbols before constructing the runtime.
- `FixUpDynamicType` adjusts dynamic type results to match pointer static values.
- `CreateExceptionResolver` creates a throw breakpoint on `objc_exception_throw`.
- `CreateObjectChecker` returns a no-op utility function placeholder.
- `ReadObjCLibrary`, `IsModuleObjCLibrary`, and `ModulesDidLoad` manage runtime library discovery.

## Control flow

Plugin creation starts with `CreateInstance`. It rejects non-Objective-C requests, null processes, and Apple triples. It scans target images for a likely GNUstep runtime module. On ELF, it requires a GNUstep Objective-C personality function symbol; on Windows, it requires `__objc_load`. If checks pass, it constructs `GNUstepObjCRuntime`, whose constructor calls `ReadObjCLibraryIfNeeded`.

Object description is unsupported and returns string errors. `CouldHaveDynamicValue` delegates to `CompilerType::IsPossibleDynamicType` with Objective-C enabled and C++ disabled. `GetDynamicTypeAndAddress` currently returns false, so this plugin does not yet compute actual dynamic Objective-C types. `FixUpDynamicType` still adjusts a supplied dynamic type/name so pointer static values become pointer dynamic values.

Exception handling supports throw breakpoints only, using `BreakpointResolverName` for `objc_exception_throw`. Trampoline stepping and ISA-to-descriptor updates are TODO stubs. `ModulesDidLoad` retries Objective-C library discovery as new modules load.

## Dependencies

The implementation uses LLDB module, plugin manager, utility-function, execution-context, process, target, architecture, symbol, regular-expression, value-object, and Clang type-system support. It depends on `ObjCLanguageRuntime` base behavior for module-library discovery helpers and runtime contracts.

## Integration points

The plugin participates in LLDB's `LanguageRuntime` selection for Objective-C on non-Apple GNUstep/libobjc2 targets. It integrates with target image lists for detection, breakpoint resolution for Objective-C exceptions, utility function creation for object checking, and module-load notification for delayed runtime discovery.

## Risks

Runtime detection is heuristic and depends on library names plus a small set of mandatory symbols. Dynamic type resolution, object descriptions, trampoline stepping, lazy class naming, and dynamic class descriptor updates are not implemented, so debugging quality is limited. The object checker is a placeholder that does not validate selector support or object identity. Platform coverage is limited to ELF and Windows checks in this file.

## Test/build signals

Build coverage comes through `lldbPluginGNUstepObjCRuntime`. Runtime signals include plugin selection for GNUstep/libobjc2 programs, rejection of Apple targets, throw breakpoint creation on `objc_exception_throw`, successful module discovery on initial load and `ModulesDidLoad`, and explicit unsupported-object-description errors. Missing dynamic types are expected with the current implementation.
