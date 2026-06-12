# Research: sources/llvm-project/libcxx/include/__random/random_device.h

## Purpose
Declares `std::random_device`, the implementation-defined nondeterministic random source wrapper. The header provides ABI-visible declarations while platform-specific behavior is implemented elsewhere.

## Important APIs/Data Structures
When `_LIBCPP_HAS_RANDOM_DEVICE` is enabled, `random_device` exposes `result_type = unsigned`, static `_Min` and `_Max`, `min`, `max`, constructors taking an optional token, destructor, `operator()`, and `entropy`. Copy and assignment are deleted.

## Control Flow
The default constructor delegates to the token constructor with `"/dev/urandom"` outside C++03. The class stores a file descriptor under `_LIBCPP_USING_DEV_RANDOM`; otherwise it may keep padding for ABI compatibility, notably on Apple platforms.

## Dependencies
Uses libc++ configuration macros and `<string>`. ABI annotations and platform macros determine layout and availability.

## Integration Points
Used by `<random>` users who need a seed source for engines or distributions. The declaration is exported from the libc++ ABI, so out-of-line definitions must match the exact layout selected by macros.

## Risks
ABI compatibility is the main risk: changing private fields or macro guards can break binary layout. Runtime behavior depends on platform entropy APIs and token interpretation outside this header. `_LIBCPP_HAS_RANDOM_DEVICE` gating must match build configuration.

## Test/Build Signals
Build tests should check availability under configurations with and without random device support. ABI tests should validate object layout on platforms with compatibility padding. Runtime tests belong with the out-of-line implementation and should cover token construction, `entropy`, noncopyability, and result bounds.
