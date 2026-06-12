# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tsd.h

## Purpose
Defines Scudo thread-specific data storage for allocator caches and quarantine state.

## Important APIs/Data Structures
`TSD<Allocator>` contains a mutex, precedence timestamp, size-class allocator cache, quarantine cache, and destructor-iteration counter; methods include `init`, `tryLock`, `lock`, `unlock`, `commitBack`, and cache accessors.

## Control Flow
Initialization lets the allocator create per-TSD caches. Fast paths try to lock and clear precedence; failed tries stamp a precedence value for shared-TSD arbitration. On teardown, `commitBack` returns cached state to the allocator.

## Dependencies
Depends on atomic helpers, common alignment/time helpers, `HybridMutex`, pthread destructor constants, and allocator-provided nested types and methods.

## Integration Points
Both exclusive and shared TSD registries compose this type; allocator operations access per-thread or shared caches through its guarded getters.

## Risks
Thread-safety analysis is partially bypassed because TSD access aliases through registry APIs. Precedence uses relaxed atomics and is only a heuristic. Destructor iteration behavior depends on pthread TLS semantics.

## Test/Build Signals
Build signals are template instantiation by registry configurations. Runtime signals include cache lock assertions in debug builds and correct cache drain/commit behavior during thread teardown.
