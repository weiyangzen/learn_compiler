# Research: sources/linux/arch/microblaze/include/asm/current.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/current.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Register used to hold the current task pointer while in the kernel. Any `call clobbered' register without a special meaning should be OK, but check asm/microblaze/kernel/entry.S to be sure.

## Important APIs/Data Structures
Macro surface: _ASM_MICROBLAZE_CURRENT_H, CURRENT_TASK.

## Control Flow
Compile-time flow is shaped by macros like _ASM_MICROBLAZE_CURRENT_H, CURRENT_TASK, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its integration point is inclusion: translation units pull this header in to inherit architecture constants or generated definitions.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
