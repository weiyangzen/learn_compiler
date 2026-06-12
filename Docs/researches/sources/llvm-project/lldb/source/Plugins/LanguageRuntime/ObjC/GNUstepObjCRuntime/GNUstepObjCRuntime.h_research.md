# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/GNUstepObjCRuntime/GNUstepObjCRuntime.h

## Purpose

This header declares LLDB's GNUstep/libobjc2 Objective-C runtime plugin. It defines the runtime's plugin interface, language-runtime overrides, Objective-C runtime hooks, and the small amount of state needed to remember the runtime module.

## Important APIs/data structures

- `GNUstepObjCRuntime` derives from `ObjCLanguageRuntime`.
- Static plugin APIs include `ID`, `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.
- `GetPluginName` returns `gnustep-objc-libobjc2`.
- Language runtime overrides cover object descriptions, dynamic value eligibility, dynamic type/address lookup, dynamic type fixup, exception breakpoint resolution, and trampoline stepping.
- Objective-C runtime overrides cover module identification, runtime-library reading, library-read state, object checker creation, runtime version, and ISA descriptor-map updates.
- `m_objc_module_sp` stores the detected GNUstep Objective-C runtime module.

## Control flow

LLDB calls `CreateInstance` through the plugin manager. Once constructed, callers interact with this class through `LanguageRuntime` and `ObjCLanguageRuntime` virtual methods. Module-load events call `ModulesDidLoad`, which may discover the runtime library after process launch.

## Dependencies

The header depends on LLDB `LanguageRuntime`, private LLDB declarations, `ObjCLanguageRuntime`, LLVM `StringRef`, LLVM `Error`, and `std::optional`. The constructor is protected so instances are created through `CreateInstance`.

## Integration points

This runtime plugs into the same Objective-C language runtime framework as the Apple implementation but reports `ObjCRuntimeVersions::eGNUstep_libobjc2`. It integrates with process module lists, exception breakpoints, object checker utility functions, and LLDB dynamic-value queries.

## Risks

The declared API surface is broader than the implemented feature set. Several overrides currently have minimal or placeholder behavior in the `.cpp`, so callers must tolerate unsupported descriptions, absent dynamic type resolution, and no trampoline plan. `m_objc_module_sp` is the only runtime-library state, so richer class caching would require additional structures.

## Test/build signals

Compilation validates the runtime contract against `ObjCLanguageRuntime`. Runtime tests should verify plugin registration, module detection, `HasReadObjCLibrary`, exception resolver creation, and graceful handling of unimplemented dynamic type and trampoline APIs.
