# Research: sources/llvm-project/lldb/source/API/SBLaunchInfo.cpp

## Purpose
`SBLaunchInfo.cpp` implements the public process-launch configuration object. It wraps `ProcessLaunchInfo` and exposes executable, arguments, environment, launch flags, I/O actions, listeners, shell behavior, and scripted-process metadata.

## Important APIs/data structures
The private `SBLaunchInfoImpl` derives from `ProcessLaunchInfo` and caches an `Environment::Envp` array. Public APIs include user/group IDs, executable file, listener/shadow listener, argument and environment mutation, working directory, launch flags, process plugin, shell settings, resume count, file actions, launch event data, detach-on-error, scripted process class/dictionary, `ref`, and `set_ref`.

## Control flow
Construction initializes launch flags with debug and disable-ASLR defaults and optionally sets argv. Most getters/setters delegate into `ProcessLaunchInfo`. Environment setters merge or replace `Environment`, then call `RegenerateEnvp` to keep `GetEnvironmentEntryAtIndex` valid. Scripted-process methods preserve class name and dictionary together by rebuilding `ScriptedMetadata`.

## Dependencies
Dependencies include `ProcessLaunchInfo`, `Environment`, `Listener`, `StructuredDataImpl`, `ScriptedMetadata`, `SBEnvironment`, `SBFileSpec`, `SBListener`, `SBStructuredData`, and instrumentation.

## Integration points
`SBLaunchInfo` is consumed by platform and target launch APIs and by scripted-process setup. Listener and shadow-listener fields connect launch events to public event handling.

## Risks
Copies share the same `m_opaque_sp`, so mutating one copied `SBLaunchInfo` mutates the shared launch configuration. `GetEnvironmentEntryAtIndex` checks `idx > GetNumEnvironmentEntries()` rather than `>=`, so requesting exactly the count can index the cached envp terminator. Metadata setters silently ignore invalid structured data.

## Test/build signals
Tests should cover argument/environment append versus replace, envp regeneration, shared-copy behavior, scripted class/dictionary preservation, file actions, shell expansion, and platform launch round-trips. Build signals include `ProcessLaunchInfo`, `Environment`, and `ScriptedMetadata` API changes.
