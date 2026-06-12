# Research: sources/llvm-project/libcxx/include/__memory/shared_count.h

## Purpose
Defines shared ownership reference-count control primitives used by `shared_ptr` and `weak_ptr`.

## Important APIs/Data Structures
Includes atomic refcount increment/decrement helpers, `__shared_count` for strong owners, and `__shared_weak_count` for combined strong/weak ownership. Virtual hooks dispose owned objects and destroy control blocks.

## Control Flow
Reference increments use relaxed atomic addition when threads are enabled. Decrements use atomic subtraction; when the last strong owner releases, virtual disposal runs and weak ownership is released. `use_count` reads the strong count and adds one to the stored owners value.

## Dependencies
Uses configuration threading macros, `addressof`, and `<typeinfo>`.

## Integration Points
Core implementation substrate for `shared_ptr`, `weak_ptr`, and `enable_shared_from_this` control-block behavior.

## Risks
Memory ordering and off-by-one count representation are subtle. ABI-exported classes and legacy inline-function toggles constrain changes.

## Test/Build Signals
Signals include shared/weak lifetime tests, multithreaded reference churn, `use_count`, last-release disposal order, no-thread builds, RTTI/typeinfo interactions, and ABI symbol checks.
