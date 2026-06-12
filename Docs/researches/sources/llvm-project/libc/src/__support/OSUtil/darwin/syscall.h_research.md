# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/syscall.h

## Purpose
Selects the Darwin architecture-specific syscall implementation and provides a typed templated wrapper.

## Important APIs/Data Structures
The template `syscall_impl<R, Ts...>` casts arguments to long, calls the untyped architecture overload, and converts the return with `cpp::bit_or_static_cast<R>`.

## Control Flow
The header includes `aarch64/syscall.h` when targeting any ARM architecture and errors out for unsupported architectures. The template statically rejects more than six arguments.

## Dependencies
It depends on bit helpers, common support, config macros, and architecture property macros.

## Integration Points
Darwin OSUtil exit and stderr helpers call this wrapper for raw syscalls.

## Risks
Only ARM architecture inclusion is supported in the listed file. Return conversion uses bit/static casting, so callers must choose an appropriate result type and handle errors.

## Test/Build Signals
Build tests should cover supported ARM targets and unsupported architecture errors. Template arity and return type conversions should be compiled.
