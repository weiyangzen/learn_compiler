# Research: sources/linux/arch/xtensa/include/asm/switch_to.h

## Purpose
- Defines the public context-switch wrapper around Xtensa's low-level `_switch_to` implementation.

## Important APIs/Data Structures
- Declaration of `_switch_to(void *last, void *next)` and the `switch_to(prev, next, last)` macro wrapper.

## Control Flow
- The macro simply forwards to `_switch_to` and captures the previous task pointer in the caller-provided `last` slot.

## Dependencies
- Depends on the assembly implementation exported from `entry.S`.

## Integration Points
- Used by the generic scheduler context-switch machinery for Xtensa.

## Risks
- Low local complexity, but the declaration and macro must match the actual low-level calling convention exactly.

## Test/Build Signals
- Build signal is successful scheduler linkage against `_switch_to`.
- Runtime signal is stable task switching across user, kernel-thread, and coprocessor-owning tasks.
