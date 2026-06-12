# Research: sources/linux/include/linux/error-injection.h

## Purpose
Declares function error-injection query helpers for determining whether an address can be fault-injected and what error type is injectable.

## Important APIs/Data Structures
APIs are `within_error_injection_list(unsigned long addr)` and `get_injectable_error_type(unsigned long addr)`. The header also includes architecture-generic error-injection definitions.

## Control Flow
Fault-injection tooling checks whether a target function address is in the injectable list and retrieves the allowed error class. Without `CONFIG_FUNCTION_ERROR_INJECTION`, the checks return false and `-EOPNOTSUPP`.

## Dependencies
Includes compiler and errno headers plus `asm-generic/error-injection.h`.

## Integration Points
Integrates with kernel fault-injection/debugfs/kprobe-style facilities and architecture-provided injectable function annotations.

## Risks
Incorrectly marking functions injectable can violate calling conventions or corrupt state. Disabled-config stubs must be handled by callers.

## Test/Build Signals
Signals include builds with and without `CONFIG_FUNCTION_ERROR_INJECTION`, attempts to inject into allowed/disallowed functions, and validation of returned injectable error types.
