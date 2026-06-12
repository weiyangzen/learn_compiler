# Research: sources/linux/arch/s390/include/asm/uaccess.h

## Purpose

Implements the s390 user-memory access primitives, inline copy loops, and typed get_user/put_user helpers around storage-keyed accesses.

## Important APIs/Data Structures

- Key macros/constants: `__S390_UACCESS_H`, `uaccess_kmsan_or_inline`, `uaccess_kmsan_or_inline`, `INLINE_COPY_FROM_USER`, `INLINE_COPY_TO_USER`, `DEFINE_PUT_USER_NOINSTR(type)`, `DEFINE_PUT_USER_NOINSTR(type)`, `DEFINE_PUT_USER(type)`, ....
- Callable helpers or declarations: `debug_user_asce`, `__put_user_bad`, `__get_user_bad`, `strncpy_from_user`, `strnlen_user`, `__mvc_kernel_nofault_bad`.
- Direct dependencies pulled into the interface: `<linux/pgtable.h>`, `<asm/asm-extable.h>`, `<asm/processor.h>`, `<asm/extable.h>`, `<asm/facility.h>`, `<asm-generic/access_ok.h>`, ....

## Control Flow

Most runtime behavior is embedded in inline helpers. Callers enter through small wrappers, the helpers manipulate registers or lowcore-backed state with inline assembly/atomic operations, and the result is returned immediately to a higher-level scheduler, locking, timekeeping, or memory-access path.

## Dependencies

It directly depends on `<linux/pgtable.h>`, `<asm/asm-extable.h>`, `<asm/processor.h>`, `<asm/extable.h>`, `<asm/facility.h>`, `<asm-generic/access_ok.h>`, `<asm/asce.h>`, `<linux/instrumented.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Because the header touches user memory, incorrect size checks or exception-table wiring would have direct correctness and security impact.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 485 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
