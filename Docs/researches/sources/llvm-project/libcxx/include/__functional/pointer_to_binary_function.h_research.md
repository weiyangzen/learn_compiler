# Research: sources/llvm-project/libcxx/include/__functional/pointer_to_binary_function.h

## Purpose
This header implements the removed/deprecated `std::pointer_to_binary_function` and binary `std::ptr_fun` adapter.

## Important APIs/Data Structures
`pointer_to_binary_function<Arg1, Arg2, Result>` stores a raw function pointer taking two arguments and derives from `__binary_function<Arg1, Arg2, Result>`. `ptr_fun(Result (*)(Arg1, Arg2))` constructs it.

## Control Flow
The call operator invokes the stored function pointer with the two provided arguments.

## Dependencies
It depends on `__config` and `__functional/binary_function.h`.

## Integration Points
This exists for legacy `<functional>` source compatibility in C++14-and-earlier or with removed-binder compatibility enabled.

## Risks
The adapter has no null-pointer guard; it preserves old behavior. Availability and deprecation attributes must remain aligned with standard mode.

## Test/Build Signals
Tests should cover binary `ptr_fun`, function pointer invocation, legacy typedefs, deprecation diagnostics, and macro-enabled availability in newer modes.
