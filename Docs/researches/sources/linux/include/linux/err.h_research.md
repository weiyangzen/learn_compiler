# Research: sources/linux/include/linux/err.h

## Purpose
Defines the kernel's error-pointer encoding helpers, allowing APIs to return either a valid pointer or a negative errno encoded as a pointer.

## Important APIs/Data Structures
`MAX_ERRNO` defines the encodable errno range. Helpers include `IS_ERR_VALUE()`, `ERR_PTR()`, `INIT_ERR_PTR()`, `ERR_PTR_PCPU()`, `IOMEM_ERR_PTR()`, `PTR_ERR()`, `PTR_ERR_PCPU()`, `IS_ERR()`, `IS_ERR_PCPU()`, `IS_ERR_OR_NULL()`, `ERR_CAST()`, and `PTR_ERR_OR_ZERO()`.

## Control Flow
Pointer-returning functions encode failures with `ERR_PTR(-errno)`. Callers test with `IS_ERR()` or `IS_ERR_OR_NULL()`, extract with `PTR_ERR()`, or propagate with `PTR_ERR_OR_ZERO()`. Address-space-specific macros support percpu and I/O memory pointers.

## Dependencies
Includes compiler/types headers and `asm/errno.h`.

## Integration Points
Used across driver core, VFS, memory management, and subsystem APIs that prefer pointer-or-error returns.

## Risks
Forgetting to test before dereference can crash. Passing valid high-address pointers into `IS_ERR_VALUE()` depends on architecture reserving the error range. `ERR_CAST()` should only cast known error pointers.

## Test/Build Signals
Signals include sparse address-space checks, unit/build coverage of pointer-return APIs, and static analysis for unchecked `__must_check` results.
