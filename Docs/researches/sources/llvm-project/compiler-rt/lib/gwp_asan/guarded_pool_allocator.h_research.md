# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/guarded_pool_allocator.h

## Purpose
This header declares the singleton-style GWP-ASan allocator class and its public interface for sampled allocation, deallocation, iteration, crash reporting, and metadata inspection.

## Important APIs/Data Structures
The central type is `gwp_asan::GuardedPoolAllocator`. Public APIs include `init`, `uninitTestOnly`, `disable`, `enable`, `iterate`, `shouldSample`, `pointerIsMine`, `allocate`, `deallocate`, `getSize`, metadata/state accessors, and crash-report hooks. Protected helpers expose backing-size and alignment logic for tests.

## Control Flow
After zero-initial construction, `shouldSample()` and `pointerIsMine()` are safe disabled no-ops. `init()` transitions the instance to a thread-safe allocator. `shouldSample()` uses a thread-local countdown and random regeneration. Allocator operations are synchronized by `PoolMutex` and `BacktraceMutex`.

## Dependencies
It depends on common metadata, definitions, mutexes, options, platform-specific guarded-pool headers, and TLS helpers. The platform-specific `.cpp` files provide private mapping and page primitives declared here.

## Integration Points
Supporting allocators embed or singleton-own this class and delegate sampled allocations to it. Optional SEGV handling and crash APIs inspect its state and metadata. Tests subclass it to expose protected alignment helpers.

## Risks
The class is intended as a lifetime singleton and deliberately leaks mappings in normal destruction. Public functions are only thread-safe after `init()`. `pointerIsMine()` checks address range, so callers must still respect liveness and exact-pointer requirements.

## Test/Build Signals
Most GWP-ASan unit tests compile against this header. Build success also validates that exactly one platform-specific map/mutex implementation supplies the private methods.
