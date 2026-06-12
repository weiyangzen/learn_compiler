# Research: sources/llvm-project/lld/include/lld/Common/LLVM.h

## Purpose
Provides common LLVM forward declarations and `using` imports so LLD code can refer to core LLVM types unqualified.

## Important APIs/Data Structures
Imports casting helpers, `ArrayRef`, `MutableArrayRef`, `Error`, `Expected`, `MemoryBufferRef`, `SmallString`, `SmallVector`, `StringRef`, `Twine`, and selected WebAssembly object/type names. It also specializes `std::hash<llvm::StringRef>` using `llvm::hash_value`.

## Control Flow
Headers include this file instead of pulling many LLVM headers directly, reducing compile coupling while keeping common types available.

## Dependencies
Directly includes only LLVM hashing and `StringRef` plus casting support; forward-declares the rest.

## Integration Points
Used broadly across LLD common and backend headers as the common type import layer.

## Risks
Adding heavy includes here can increase build time globally. Forward declarations must stay compatible with actual LLVM declarations.

## Test/Build Signals
Full project compilation is the main signal; any mismatch in imported names or forward declarations fails widely.
