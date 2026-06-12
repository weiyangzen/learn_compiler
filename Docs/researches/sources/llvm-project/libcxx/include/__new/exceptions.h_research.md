# Research: sources/llvm-project/libcxx/include/__new/exceptions.h

## Purpose

Declares allocation exception types and internal throw helpers for failed allocation and invalid array lengths.

## Important APIs/data structures

Defines `bad_alloc`, `bad_array_new_length`, exported `__throw_bad_alloc`, and inline `__throw_bad_array_new_length`. MSVC/vcruntime configurations use alternate class definitions compatible with platform exception bases.

## Control flow

Throw helpers throw the corresponding exception when exceptions are enabled. In no-exception mode, the inline helper calls libc++ verbose abort for invalid array length; `__throw_bad_alloc` is exported for implementation use.

## Dependencies

Depends on `exception`, type info availability, libc++ configuration, and platform runtime exception compatibility.

## Integration points

Used by global `operator new`, allocation helpers, containers, and algorithms that need standard allocation failure signaling.

## Risks

Exception class ABI and `what()` behavior are externally visible. No-exception behavior must be deterministic. Platform-specific class definitions must not conflict with runtime headers.

## Test/build signals

Build signals include allocation exception tests across normal, no-exception, and MSVC-compatible configurations. Runtime signals include catching `bad_alloc`/`bad_array_new_length` and expected abort behavior when exceptions are disabled.
