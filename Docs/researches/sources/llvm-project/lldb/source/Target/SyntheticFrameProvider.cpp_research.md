# Research: sources/llvm-project/lldb/source/Target/SyntheticFrameProvider.cpp

## Purpose
`SyntheticFrameProvider.cpp` implements the base factory and descriptor support for LLDB synthetic frame providers. These providers can construct alternate stack frame lists from existing input frames, either through scripted provider descriptors or named C++ provider plugins.

## Important APIs and Data Structures
- `SyntheticFrameProvider` stores the input `StackFrameListSP` used by a provider and defines factory entry points for provider creation.
- `ScriptedFrameProviderDescriptor` carries scripted metadata, script interface, thread filters, and displayable identity fields.
- `ScriptedFrameProviderDescriptor::Dump` prints id, name, description, priority, and thread filter details.
- Descriptor helpers `GetHash`, `GetDescription`, and `GetPriority` delegate to scripted metadata and `ScriptedFrameProviderInterface` when available.
- `SyntheticFrameProvider::CreateInstance` has one overload for scripted descriptors and another for a named C++ plugin plus thread specs.

## Control Flow
The base provider constructor moves in the input frame list. Descriptor dumping writes basic metadata, conditionally asks the script interface for description and priority, and prints either an all-threads filter or each `ThreadSpec`.

Scripted-provider creation first rejects null input frames, then iterates all `PluginManager::GetScriptedFrameProviderCreateCallbacks()`. Errors are logged to the Target log and skipped; the first non-null provider is returned. If no callback succeeds, the function returns an LLVM string error.

Named C++ provider creation also rejects null input frames, looks up a single create callback by plugin name, returns an error if the plugin is missing, invokes it with input frames and thread specs, propagates callback errors, returns a non-null provider, or reports that the plugin returned null.

## Dependencies
The file depends on `SyntheticFrameProvider`, `StackFrameList`, `ThreadSpec`, `PluginManager`, `ScriptedFrameProviderInterface`, `LLDBLog`, `Status`, `Stream`, LLVM `Expected`, and LLVM string errors.

## Integration Points
`StackFrameList` uses `SyntheticFrameProvider` through `SyntheticStackFrameList` to lazily fetch provider-produced frames. Command and target code can register scripted frame provider descriptors, then the factory bridges descriptors to provider plugins through `PluginManager`. Thread filters in descriptors allow providers to apply only to matching threads.

## Risks
Scripted provider creation deliberately tolerates individual plugin errors and continues searching, so failures can be visible only in logs until all providers fail. Named C++ creation is stricter and reports missing or null plugins directly. Descriptor description and priority require both interface and metadata; absent script state produces empty or default output. Provider implementations must avoid recursive frame-list fetches and must maintain frame identity expectations when producing synthetic frames.

## Test/Build Signals
Build coverage requires plugin manager callbacks, scripted provider interfaces, and Target stack-frame types. Tests should cover descriptor dumping with and without descriptions/priorities/thread filters, null input frame errors, scripted callback errors followed by later success, no suitable scripted plugin, missing named C++ plugin, named plugin errors, null named-plugin returns, and integration with synthetic stack-frame list lazy fetching.
