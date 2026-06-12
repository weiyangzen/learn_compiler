# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxQueue.cpp

## Purpose
Implements a libc++ queue/priority_queue adapter synthetic provider by delegating to the wrapped container's synthetic value.

## Important APIs/data structures
Defines QueueFrontEnd and LibcxxQueueFrontEndCreator. The important member is container field c and the cached synthetic container ValueObject pointer.

## Control flow
Update finds child c, obtains its synthetic value, and caches it. CalculateNumChildren, GetChildAtIndex, and GetIndexOfChildWithName forward directly to the synthetic container when present.

## Dependencies
Depends on LibCxx.h, FormattersHelpers, ValueObject, and LLVM ErrorExtras.

## Integration points
Allows libc++ container adaptors to reuse existing vector/deque/list synthetic providers rather than duplicating container traversal logic.

## Risks
If c has no synthetic value or its own provider fails, queue display is empty. The raw cached pointer relies on ValueObject cluster lifetime and is reset on Update.

## Test/build signals
No local tests. Runtime validation should inspect queue and priority_queue backed by different containers and confirm child indexing mirrors the wrapped container.
