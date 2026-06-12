# Research: sources/linux/arch/x86/math-emu/fpu_system.h

## Purpose
Bridges the architecture-neutral emulator logic to Linux/x86 task, memory, descriptor-table, and user-access details.

## Important APIs/Data Structures
Important helpers include `FPU_get_ldt_descriptor()`, `seg_get_base()`, `seg_get_limit()`, `seg_get_granularity()`, `seg_expands_down()`, `seg_execute_only()`, and `seg_writable()`. The header also defines the main state aliases `I387`, `FPU_info`, `control_word`, `partial_status`, `registers`, `top`, `instruction_address`, `operand_address`, and user-access macros like `FPU_get_user()` and `FPU_copy_from_user()`.

## Control Flow
The inline helpers query LDT entries and segment properties so the emulator can reproduce segmented addressing rules. The macros then route all runtime state reads/writes into the current task's software-FPU storage and abort on unsafe user-memory access.

## Dependencies
Depends on Linux task/mm headers, x86 descriptor and MMU-context definitions, `x86_task_fpu(current)`, and uaccess facilities.

## Integration Points
Every emulator execution file uses this header to reach task state, status/control words, and segmented-address metadata. It is the subsystem's Linux-specific adaptation layer.

## Risks
This file hardcodes how emulator state is embedded in the current task's FPU save area. Structural changes in `fpstate`, descriptor handling, or register-save layout would require synchronized updates here or the emulator would read/write the wrong memory.

## Test/Build Signals
No direct tests exist. Successful inclusion across the subsystem and correct task-state integration at runtime are the main signals.
