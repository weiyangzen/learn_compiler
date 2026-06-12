# Research: sources/linux/arch/um/include/shared/user.h

## Purpose
- Defines the shared UML host/kernel contract for `user.h`, so both sides of the architecture can agree on ABI, helpers, or address-space conventions.

## Important APIs/Data Structures
- Primary callable surface includes `printk`, `print_hex_dump`, `panic`, `_printk`, `in_aton`, `strlcat`.
- Important constants/macros include `ARRAY_SIZE`, `UM_KERN_EMERG`, `UM_KERN_ALERT`, `UM_KERN_CRIT`, `UM_KERN_ERR`, `UM_KERN_WARNING`, `UM_KERN_NOTICE`, `UM_KERN_INFO`, `UM_KERN_DEBUG`, `UM_KERN_CONT`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `printk`, `print_hex_dump`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `generated/asm-offsets.h`, `linux/types.h`, `stddef.h`, `sys/types.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `generated/asm-offsets.h`, `linux/types.h`, `stddef.h`, `sys/types.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
