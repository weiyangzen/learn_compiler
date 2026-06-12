# Research: sources/linux/arch/powerpc/include/asm/book3s/tlbflush.h

## Purpose
Dispatcher header for Book3S TLB flush definitions. It presents one include path for either PPC64 or PPC32 Book3S invalidation helpers.

## Important APIs/Data Structures
Its only exported behavior is including `book3s/64/tlbflush.h` or `book3s/32/tlbflush.h` according to `CONFIG_PPC64`.

## Control Flow
No runtime control flow exists; the preprocessor selects the target implementation.

## Dependencies
Depends on both backend TLB flush headers staying compatible with the expectations of common Book3S callers.

## Integration Points
Common Book3S MM code can include this wrapper without spelling separate 32-bit/64-bit paths.

## Risks
Hidden backend differences are the main maintenance hazard. A caller may believe it is using a uniform API while behavior differs significantly between PPC32 hash and PPC64 hash/radix implementations.

## Test/Build Signals
Build signal is successful inclusion in both word-size configurations. Runtime semantics come wholly from whichever backend the config selects.
