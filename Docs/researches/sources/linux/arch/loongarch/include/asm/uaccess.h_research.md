# Research: sources/linux/arch/loongarch/include/asm/uaccess.h

## Purpose
Implements the LoongArch user-memory access layer: bounds checks, exception-safe raw copy helpers, and scalar get/put interfaces that gate every user pointer dereference.

## Important APIs/Data Structures
Key types: `__large_struct`. Notable macros/constants: `__LSW`, `__MSW`, `__UA_LIMIT`, `get_user`, `put_user`, `__get_user`, `__put_user`, `__m`, `__get_user_common`, `__get_kernel_common`. Key entry points: `__copy_user`, `__clear_user`, `strncpy_from_user`, `strnlen_user`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `__copy_user`, `__clear_user`, `strncpy_from_user`, `strnlen_user`. Behavior changes materially under configuration guards such as `CONFIG_64BIT`.

## Dependencies
Direct dependencies visible in this file include `linux/kernel.h`, `linux/string.h`, `linux/extable.h`, `asm/pgtable.h`, `asm/extable.h`, `asm/asm-extable.h`, `asm-generic/access_ok.h`. Important configuration gates are `CONFIG_64BIT`.

## Integration Points
It integrates tightly with generic MM and fault-handling code, which expects these arch hooks to obey Linux-wide semantics while encoding LoongArch-specific hardware details.

## Risks
Any bounds-check or exception-table mistake can turn user pointers into kernel memory disclosure/corruption bugs. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_64BIT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct. ABI and fault-path testing matter more than unit tests because correctness depends on exact register layouts and exception recovery behavior.
