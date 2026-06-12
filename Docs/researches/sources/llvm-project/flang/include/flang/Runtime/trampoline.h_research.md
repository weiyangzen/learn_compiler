# Research: sources/llvm-project/flang/include/flang/Runtime/trampoline.h

## Purpose
Declares W^X-compliant runtime trampoline pool management for internal procedures with host association, avoiding writable/executable stack trampolines.

## Important APIs/Data Structures
- `TrampolineInit(void *scratch, const void *calleeAddress, const void *staticChainAddress)` allocates/configures a trampoline handle.
- `TrampolineAdjust(void *handle)` returns the callable function pointer.
- `TrampolineFree(void *handle)` releases the pool slot.
- The pool is fixed-size by default and can be configured via `FLANG_TRAMPOLINE_POOL_SIZE`.

## Control Flow
When an internal procedure needs a procedure pointer with host association, lowering initializes a trampoline with callee and static chain addresses, adjusts it to a callable address, and frees it at every host-procedure exit.

## Dependencies
Includes `entry-names.h`. The comments reference target ABI support and the design document for implementation details.

## Integration Points
Used by lowering for internal procedures and static-chain passing. It integrates with architecture-specific executable pool implementation for x86-64 and AArch64.

## Risks
Failure to free handles leaks fixed pool slots. Calling adjusted pointers after free is invalid. Unsupported architectures or exhausted pools are fatal. ABI register setup for the static chain is architecture-specific and security-sensitive.

## Test/Build Signals
Tests should cover nested/internal procedure calls, multiple live trampolines, free-on-all-exits behavior, pool exhaustion diagnostics, invalid unsupported-architecture handling, and W^X memory permissions where testable.
