# Research: sources/gcc/libstdc++-v3/include/bits/memoryfwd.h

## Purpose
`bits/memoryfwd.h` is the forward-declaration header for `<memory>`. It exposes allocator-related names early so other headers can refer to them without importing full allocator implementations.

## Important APIs/Data Structures
- Forward declarations for `allocator<T>` and the legacy `allocator<void>` specialization.
- C++11 declarations for `uses_allocator` and `allocator_traits`.
- Optional C++23 `allocation_result<_Pointer, _Size>` when `__glibcxx_allocate_at_least` is enabled.

## Control Flow
This header contains no runtime code. Compile-time control is determined by:
- language-version checks that decide whether `uses_allocator` and `allocator_traits` exist;
- `__glibcxx_allocate_at_least`, which decides whether `allocation_result` is declared.

## Dependencies
- `bits/c++config.h` for ABI/configuration.
- `bits/version.h` for feature-test macro plumbing.

## Integration Points
- Shared by allocator implementations such as `bits/new_allocator.h` and PMR support in `bits/memory_resource.h`.
- Gives containers and utilities a common declaration point for allocator protocol types.
- `allocation_result` is the bridge type for `allocate_at_least`-style APIs introduced in newer standards.

## Risks
- Because this header only declares, it must stay exactly synchronized with the real allocator definitions elsewhere.
- Conditional declaration of `allocation_result` means consumers must respect the same feature macro set or face portability/ODR issues.
- Retaining `allocator<void>` for older standards keeps legacy compatibility concerns alive.

## Test/Build Signals
- Failures surface as missing declarations or template substitution issues in allocator-aware containers and utilities.
- Feature-test coverage should verify the presence or absence of `allocation_result` matches the configured standard/library mode.
- This header is primarily a compile-graph dependency node rather than a runtime behavior source.
