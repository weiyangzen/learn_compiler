# Research: sources/llvm-project/lldb/include/lldb/Target/JITLoaderList.h

## Purpose
`JITLoaderList.h` declares the process-owned container for active JIT loader plugins.

## Important APIs/Data Structures
`JITLoaderList` stores `std::vector<lldb::JITLoaderSP> m_jit_loaders_vec` guarded by `std::recursive_mutex m_jit_loaders_mutex`. It provides `Append`, `Remove`, `GetSize`, `GetLoaderAtIndex`, `DidLaunch`, `DidAttach`, and `ModulesDidLoad`.

## Control Flow
The process appends discovered loaders, removes loaders as needed, and broadcasts lifecycle/module events through the list. Accessors lock around the vector to provide basic thread-safe list access.

## Dependencies
The header depends on `<mutex>`, `<vector>`, and `lldb-forward.h`.

## Integration Points
This is the coordination point between `Process`, `JITLoader::LoadPlugins`, and each concrete JIT loader's lifecycle callbacks.

## Risks
Recursive locking avoids simple reentrancy issues but event callbacks may still mutate the list during iteration depending on implementation details. `GetLoaderAtIndex` can return an empty shared pointer for invalid indices.

## Test/Build Signals
Tests should verify append/remove behavior, indexed access, event broadcast ordering, and safe behavior with an empty list or invalid indices.
