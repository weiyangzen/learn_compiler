# Research: sources/llvm-project/lldb/source/Target/JITLoaderList.cpp

## Purpose
Provides a synchronized collection of active JIT loader plugins for a process and forwards lifecycle/module-load events to them.

## Important APIs/data structures
`JITLoaderList` owns `m_jit_loaders_vec` guarded by `m_jit_loaders_mutex`, a recursive mutex. APIs include `Append`, `Remove`, `GetSize`, `GetLoaderAtIndex`, `DidLaunch`, `DidAttach`, and `ModulesDidLoad`.

## Control flow
Mutation and event-forwarding methods take the mutex, then update the vector or iterate over all loaders and call the corresponding virtual hook.

## Dependencies
Depends on `JITLoader`, `ModuleList`, LLVM `erase`, and LLDB shared-pointer aliases.

## Integration points
Process lifecycle code forwards launch, attach, and module-load events through this list to JIT-loader plugins.

## Risks
`GetSize` is not locked while other methods are, so concurrent mutation can make size observations stale. `GetLoaderAtIndex` does no bounds check. Event callbacks run while the recursive mutex is held, so plugin reentrancy must be considered.

## Test/build signals
Signals include JIT loader event-forwarding tests, plugin removal tests, and process lifecycle tests with multiple loaders.
