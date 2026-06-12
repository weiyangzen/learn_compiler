# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolverScripted.cpp

## Purpose
This file implements scripted breakpoint resolvers. It lets a scripting plugin, typically Python through LLDB's script interpreter, decide search depth, accept or reject symbol contexts, describe locations, report hits, and optionally override another resolver.

## Important APIs/Data Structures
`BreakpointResolverScripted` subclasses `BreakpointResolver` with resolver kind `PythonResolver`. Key state includes `m_class_name`, `m_depth`, `m_args`, `m_interface_sp`, `m_breakpoint_sent`, and `m_error`. It uses `ScriptedMetadata`, `StructuredDataImpl`, and the script interpreter's scripted breakpoint interface.

## Control Flow
Construction records the script class and arguments, then creates the script implementation immediately if a breakpoint exists. `CreateImplementationIfNeeded` is overloaded for breakpoint or target contexts: it obtains the target's `ScriptInterpreter`, creates a scripted breakpoint interface, builds plugin metadata, and asks the interface to create the plugin object. `SearchCallback` delegates to `ResolverCallback`; `GetDepth`, descriptions, location descriptions, and hit handling delegate to the script object when available. Serialization records class name and script args.

## Dependencies
The implementation depends on `Target`, `Debugger`, `CommandInterpreter`, `ScriptInterpreter`, `StructuredData`, `Breakpoint`, `BreakpointLocation`, `SearchFilter`, `SymbolContext`, and `Status`.

## Integration Points
It is called when users create scripted breakpoints or when a scripted override replaces a normal resolver. It integrates with breakpoint lifecycle via `NotifyBreakpointSet`, with structured-data breakpoint persistence, and with the script interpreter's plugin-object creation and callback contract.

## Risks
The resolver can be inert if no script interpreter exists or if `m_class_name` is empty. Creation failure stores `m_error`, but many call sites continue with no interface. `OverridesResolver` serializes the original resolver and relies on script code to understand that schema. Search callback stops immediately when no interface exists, so setup timing matters.

## Test/Build Signals
This file is part of `lldbBreakpoint`. Tests should exercise scripted breakpoint creation, resolver callback continuation/stop behavior, scripted depth, save/restore of script arguments, location descriptions, `WasHit` delegation, and failure cases for invalid script classes.
