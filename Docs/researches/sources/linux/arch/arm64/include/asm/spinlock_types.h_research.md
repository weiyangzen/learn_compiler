# Research: sources/linux/arch/arm64/include/asm/spinlock_types.h

## Purpose
This header exposes the raw queued spinlock/read-write lock type definitions for arm64 while preventing accidental direct inclusion.

## Important APIs/data structures
Its only content is the include guard check requiring either `__LINUX_SPINLOCK_TYPES_RAW_H` or `__ASM_SPINLOCK_H`, followed by inclusion of `asm-generic/qspinlock_types.h` and `asm-generic/qrwlock_types.h`.

## Control flow
There is no runtime logic. The main control is the preprocessor error if the file is included directly.

## Dependencies
It depends on the generic queued spinlock type headers.

## Integration points
The generic locking subsystem reaches this header through the sanctioned include paths. It exists to provide architecture-specific type hookup without duplicating the generic queue lock types.

## Risks
Direct inclusion is explicitly forbidden because it can break the expected include ordering. The `#error` is therefore part of the correctness contract.

## Test/build signals
The compile-time include guard check is the main signal. Successful builds through the normal lock include path demonstrate correct integration.
