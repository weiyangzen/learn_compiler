# Research: sources/llvm-project/lldb/source/Target/JITLoader.cpp

## Purpose
Defines base JIT loader construction and plugin loading for a process.

## Important APIs/data structures
`JITLoader::LoadPlugins` iterates `PluginManager::GetJITLoaderCreateCallbacks()` and appends non-null loader instances to a `JITLoaderList`. `JITLoader` stores a raw `Process *`.

## Control flow
Plugin loading is linear: each callback is invoked with the process and `force=false`; returned shared pointers are moved into the list.

## Dependencies
Depends on `PluginManager`, `Process`, and `JITLoaderList`.

## Integration points
Process startup/attach code can call this to install JIT-loader plugins that observe module loads or runtime JIT registration.

## Risks
The base class does not own the process. Plugin callbacks decide whether a loader applies, so missing registration means no JIT awareness.

## Test/build signals
Signals include JIT loader plugin registration tests, process launch/attach JIT notification tests, and module-load handling tests.
