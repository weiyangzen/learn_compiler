# Research: sources/linux/arch/microblaze/include/asm/uaccess.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/uaccess.h`. It acts as a contract consumed by C or assembly code in the same architecture area.

## Important APIs/Data Structures
Declared entry points/helpers: might_fault, __clear_user, __user_bad, typeof, __get_user_asm, __put_user_asm_8, __typeof__, __put_user_asm, and 5 more. Macro surface: _ASM_MICROBLAZE_UACCESS_H, __get_user_asm, get_user, __get_user, __put_user_asm, __put_user_asm_8, put_user, __put_user_check, and 3 more.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as might_fault, __clear_user, __user_bad, typeof, __get_user_asm, __put_user_asm_8, __typeof__, __put_user_asm, and 5 more. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_UACCESS_H, __get_user_asm, get_user, __get_user, __put_user_asm, __put_user_asm_8, put_user, __put_user_check, and 3 more, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/kernel.h>, #include <asm/mmu.h>, #include <asm/page.h>, #include <linux/pgtable.h>, #include <asm/extable.h>, #include <linux/string.h>, #include <asm-generic/access_ok.h>. Externally provided symbols referenced here: extern unsigned long __copy_tofrom_user(void __user *to,, extern long __user_bad(void). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably might_fault, __clear_user, __user_bad, typeof, __get_user_asm, __put_user_asm_8, __typeof__, __put_user_asm, __copy_tofrom_user, strnlen_user, and 3 more.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
