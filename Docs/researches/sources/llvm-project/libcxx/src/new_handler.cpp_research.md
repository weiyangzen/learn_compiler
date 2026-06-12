# Research: sources/llvm-project/libcxx/src/new_handler.cpp

## Purpose
This file defines `std::set_new_handler` and `std::get_new_handler` when libc++ owns the new-handler state for the selected ABI/runtime configuration.

## Important APIs/data structures
The key data structure is `static constinit std::new_handler __new_handler = nullptr;`. The exported APIs are `new_handler set_new_handler(new_handler handler) noexcept` and `new_handler get_new_handler() noexcept`, both placed in an intentionally unversioned `std` namespace block.

## Control flow
Preprocessor logic selects whether libc++ should define the handler based on Microsoft ABI, libc++abi, libcxxrt, libstdc++, and VCRuntime ownership. When enabled, `set_new_handler` atomically exchanges the stored function pointer and returns the old one; `get_new_handler` atomically loads the current value.

## Dependencies
The file depends on `<new>` for `new_handler` and libc++ `include/atomic_support.h` for portable atomic load/exchange on the function pointer. ABI/runtime macros control whether the definitions are emitted.

## Integration points
`new.cpp` calls `std::get_new_handler()` during allocation failure loops. User code uses `set_new_handler` to register recovery or termination callbacks. The file must coordinate with libc++abi, libstdc++, libcxxrt, and VCRuntime so only one runtime owns the symbol.

## Risks
Wrong ownership conditionals can cause duplicate symbol definitions or missing `new_handler` symbols. Atomicity matters because handlers are process-global and can be changed concurrently. The unversioned namespace is intentional ABI behavior and should not be casually changed.

## Test/build signals
Signals include ABI configuration builds, tests that `set_new_handler` returns the previous handler, concurrent load/exchange stress tests, and allocation failure tests verifying `operator new` observes the registered handler.
