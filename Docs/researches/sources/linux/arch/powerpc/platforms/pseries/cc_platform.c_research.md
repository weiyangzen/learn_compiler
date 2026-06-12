# Research: sources/linux/arch/powerpc/platforms/pseries/cc_platform.c

## Purpose
This file provides the pSeries implementation of the generic confidential-computing capability query API.

## Important APIs/data structures
The only exported API is `cc_platform_has(enum cc_attr attr)`, exported with `EXPORT_SYMBOL_GPL`. It currently recognizes `CC_ATTR_MEM_ENCRYPT` and answers it by calling `is_secure_guest()`.

## Control flow
Callers ask whether a confidential-computing attribute is present. The function switches on the requested attribute, returns `is_secure_guest()` for memory-encryption support, and returns `false` for all unrecognized attributes.

## Dependencies
The file depends on the generic `linux/cc_platform.h` contract and on pSeries secure-guest detection from `<asm/svm.h>`.

## Integration points
It plugs the pSeries secure virtual machine implementation into generic kernel users of `cc_platform_has()`, allowing architecture-neutral code to detect whether memory encryption semantics apply on this platform.

## Risks
The implementation is intentionally minimal and only reports one attribute. If future generic callers depend on additional `cc_attr` values, they will silently see `false` until this file is extended. The behavior is only correct if `is_secure_guest()` remains the right proxy for all pSeries memory-encryption semantics.

## Test/build signals
This object is only compiled when `CONFIG_ARCH_HAS_CC_PLATFORM` is selected, which for pSeries comes via `CONFIG_PPC_SVM`. Runtime validation is straightforward: secure guests should report `CC_ATTR_MEM_ENCRYPT` as present, and non-secure guests should not.
