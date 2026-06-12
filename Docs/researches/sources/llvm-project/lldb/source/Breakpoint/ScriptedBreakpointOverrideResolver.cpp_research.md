# Research: sources/llvm-project/lldb/source/Breakpoint/ScriptedBreakpointOverrideResolver.cpp

## Purpose
This file implements the small adapter that lets a scripted resolver decide whether it should replace an initially selected breakpoint resolver.

## Important APIs/Data Structures
The relevant class is `ScriptedBreakpointResolverOverride`. It stores a script class name and structured arguments from its declaration site, then constructs a temporary `BreakpointResolverScripted` candidate. It returns `lldb::BreakpointResolverSP` and uses `llvm::Error` for validation.

## Control Flow
`CheckForOverride` creates a scripted resolver without an attached breakpoint, preserving the original resolver's search depth. It calls `candidate_sp->OverridesResolver(target, initial_sp)`. If the script interface accepts the serialized original resolver, the scripted candidate is returned; otherwise an empty resolver pointer is returned. `Validate` currently returns success unconditionally.

## Dependencies
The file depends on `Breakpoint`, `BreakpointResolverScripted`, `Target`, structured argument data held by the override object, and LLVM error handling.

## Integration Points
This code sits between normal breakpoint creation and scripted customization. It lets language- or user-provided scripts inspect an ordinary resolver configuration and replace it before the breakpoint is finalized.

## Risks
`Validate` does not verify that the script module or class exists, so failures are deferred to scripted interface creation. The candidate resolver is created before any breakpoint is attached, so script code must tolerate a missing breakpoint during override checks. The override decision depends on serialization compatibility with the original resolver.

## Test/Build Signals
It is built through `lldbBreakpoint`. Tests should cover a scripted class that accepts an override, one that rejects it, invalid classes, and preservation of original resolver depth during override construction.
