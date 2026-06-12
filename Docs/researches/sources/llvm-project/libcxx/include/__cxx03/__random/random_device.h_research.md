# Research: sources/llvm-project/libcxx/include/__cxx03/__random/random_device.h

## Purpose
Declares libc++ C++03 `std::random_device`, the nondeterministic random number engine facade backed by the library's configured runtime entropy source.

## Important APIs/Data Structures
Defines `class random_device` when `_LIBCPP_HAS_NO_RANDOM_DEVICE` is not set. The class exposes `result_type unsigned`, static `_Min == 0`, `_Max == 0xFFFFFFFFu`, static `min`/`max`, a constructor from an optional `string` token defaulting to `"/dev/urandom"`, destructor, `operator()`, `entropy`, and deleted copy operations. Private storage is either a `/dev/random` file descriptor (`__f_`) or ABI-compatibility padding for configurations that no longer need the old descriptor layout.

## Control Flow
This header declares the interface and minimal platform-dependent storage; actual entropy acquisition is implemented out of line. Calls to `operator()` dispatch to the compiled libc++ implementation associated with the configured backend. `min` and `max` return the full 32-bit unsigned range.

## Dependencies
Includes `__config` and `string`; behavior and layout are controlled by `_LIBCPP_HAS_NO_RANDOM_DEVICE`, `_LIBCPP_USING_DEV_RANDOM`, `_LIBCPP_ABI_NO_RANDOM_DEVICE_COMPATIBILITY_LAYOUT`, and Apple ABI-compatibility conditionals.

## Integration Points
Exposed by `<random>` as a standard engine-like source and commonly used to seed pseudo-random engines. It bridges header-only random facilities with libc++ ABI-exported runtime code.

## Risks
Platform macro selection must match the compiled library implementation and ABI layout. Token semantics, entropy reporting, and resource lifetime are implemented outside this header. The Apple compatibility padding is ABI-sensitive, and copy deletion is required because descriptor-backed implementations own resources.

## Test/Build Signals
Build tests should cover platform configurations and class traits. Runtime tests depend on host support but should verify construction, value range, repeated calls, entropy nonnegativity, token handling, and resource cleanup where observable.
