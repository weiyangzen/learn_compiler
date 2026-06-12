# Research: sources/linux/arch/parisc/include/asm/current.h

## Purpose
Provides the PARISC current-task accessor used by low-level code and generic helpers.

## Important APIs/Data Structures
Named structures: `struct task_struct`. Defined inline/local routines: `get_current`. Important macros/constants: `current`.

## Control Flow
Access is inline and register-based rather than procedural; callers fetch the current task pointer directly from the architecture-defined location.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Used pervasively by scheduler, syscall, interrupt, and generic kernel code compiled for PARISC.

## Risks
A wrong register/stack convention here poisons almost every kernel path because `current` becomes invalid globally.

## Test/Build Signals
Signal is broad kernel stability; even simple boot and syscall activity exercises this accessor immediately.
