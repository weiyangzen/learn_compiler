# Research: sources/linux/arch/arm/kernel/return_address.c

## Purpose
This file implements `return_address()` for ARM by walking the kernel stack rather than trusting only compiler builtins.

## Important APIs/data structures
- `return_address(unsigned int level)`: exported API returning the caller return address at a requested depth.
- `save_return_addr()`: callback used while walking frames.
- `struct return_address_data`: tracks the remaining level and captured PC.

## Control flow
`return_address()` seeds a `struct stackframe` from builtin frame address, current stack pointer, builtin return address, and a local label PC. It offsets the requested depth by two to skip `return_address()` itself and its immediate frame setup. `walk_stackframe()` invokes `save_return_addr()` until the target level is reached or unwinding stops. The callback stores the selected PC and terminates the walk by returning `false`.

## Dependencies
- ARM stack walking infrastructure from `<asm/stacktrace.h>`.
- Optional kretprobe-aware unwinding support via fields set under `CONFIG_KRETPROBES`.
- Exported through `EXPORT_SYMBOL_GPL`.

## Integration points
- Used by generic kernel code that requests `return_address()` on ARM.
- Shares its underlying unwind behavior with `stacktrace.c`.

## Risks
- The exact frame skip depth is implementation-sensitive and tied to current stack-walk conventions.
- Accuracy depends on unwind support and frame-pointer/kretprobe correctness.

## Test/build signals
- Validation is indirect through debugging, tracing, or code paths that consume `return_address()`.
- Failures typically manifest as wrong caller PCs rather than explicit warnings.
