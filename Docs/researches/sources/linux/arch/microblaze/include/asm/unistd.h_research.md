# Research: sources/linux/arch/microblaze/include/asm/unistd.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/unistd.h`. It acts as a contract consumed by C or assembly code in the same architecture area. #define __ARCH_WANT_OLD_READDIR

## Important APIs/Data Structures
Macro surface: _ASM_MICROBLAZE_UNISTD_H, __ARCH_WANT_NEW_STAT, __ARCH_WANT_STAT64, __ARCH_WANT_SYS_ALARM, __ARCH_WANT_SYS_GETHOSTNAME, __ARCH_WANT_SYS_PAUSE, __ARCH_WANT_SYS_SIGNAL, __ARCH_WANT_SYS_TIME32, and 12 more.

## Control Flow
Compile-time flow is shaped by macros like _ASM_MICROBLAZE_UNISTD_H, __ARCH_WANT_NEW_STAT, __ARCH_WANT_STAT64, __ARCH_WANT_SYS_ALARM, __ARCH_WANT_SYS_GETHOSTNAME, __ARCH_WANT_SYS_PAUSE, __ARCH_WANT_SYS_SIGNAL, __ARCH_WANT_SYS_TIME32, and 12 more, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <uapi/asm/unistd.h>. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its integration point is inclusion: translation units pull this header in to inherit architecture constants or generated definitions.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
