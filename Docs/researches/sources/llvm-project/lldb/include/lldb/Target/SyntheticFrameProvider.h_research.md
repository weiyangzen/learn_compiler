# Research: sources/llvm-project/lldb/include/lldb/Target/SyntheticFrameProvider.h

## Purpose

`SyntheticFrameProvider.h` defines the descriptor and plugin interface for replacing or augmenting a thread's stack frames with synthetic frames, including script-backed providers filtered by thread specs.

## Important APIs and Data Structures

- `ScriptedFrameProviderDescriptor` holds `ScriptedMetadataSP`, `ScriptedFrameProviderInterfaceSP`, optional `ThreadSpec` filters, and a target-assigned provider ID.
- Descriptor helpers include `GetName`, `GetDescription`, `GetPriority`, `AppliesToThread`, `IsValid`, `GetID`, `SetID`, `GetHash`, and `Dump`.
- `SyntheticFrameProvider` derives from `PluginInterface` and exposes static `CreateInstance` overloads for descriptor-based plugin selection or a named C++ plugin.
- Provider instances expose `GetDescription`, optional `GetPriority`, lazy `GetFrameAtIndex`, `GetThread`, and `GetInputFrames`.

## Control Flow

Targets register descriptors and assign stable IDs. When a thread builds its stack-frame list, matching descriptors are ordered by priority and registration order, then each provider transforms the parent frame list into a new synthetic frame list. Frames are created lazily through `GetFrameAtIndex`; an error signals the end or a provider failure.

## Dependencies

The header depends on `PluginInterface`, `StackFrameList`, `ThreadSpec`, scripted metadata, `Status`, LLDB forward declarations, LLVM `Expected`/`Error`, optionals, and vectors.

## Integration Points

`Target.h` stores target-wide descriptors and invalidates thread frame providers when descriptors change. `Thread.h` loads descriptors, tracks frame-list IDs, maintains active provider input-frame stacks, and exposes provider chains to stack-frame consumers. Script interpreters supply `ScriptedFrameProviderInterface` implementations for scripted descriptors.

## Risks

Provider recursion is a key risk: code executed by a provider may request stack frames while the synthetic list is under construction. Descriptor priority and duplicate detection must stay stable or frame chains can reorder unexpectedly. Providers must handle invalid metadata, non-matching thread specs, and lazy end-of-list errors consistently.

## Test/Build Signals

Build signals include plugin and thread/target integration compiling with scripted metadata enabled. Runtime signals include provider registration/removal invalidating stacks, thread filters applying with OR semantics, equal-priority providers preserving registration order, stable frame-list IDs, and no recursive synthetic-frame construction failures.
