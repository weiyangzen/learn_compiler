# Research: sources/llvm-project/libc/src/__support/OSUtil/baremetal/exit.cpp

## Purpose
Implements baremetal `internal::exit` by delegating to a vendor-provided hook.

## Important APIs/Data Structures
The file declares `extern "C" [[noreturn]] void __llvm_libc_exit(int status)` and defines `internal::exit(int)`.

## Control Flow
`internal::exit` immediately calls `__llvm_libc_exit(status)` and does not return.

## Dependencies
It depends on `OSUtil/exit.h` and config macros.

## Integration Points
Baremetal libc exit paths depend on the platform/vendor supplying `__llvm_libc_exit`.

## Risks
Missing or incorrectly implemented vendor hook causes link failure or undefined exit behavior. No fallback loop is present.

## Test/Build Signals
Baremetal tests should link a fake `__llvm_libc_exit` and verify status forwarding and noreturn behavior.
