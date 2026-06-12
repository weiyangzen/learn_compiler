# Research: sources/linux/arch/arm/mm/extable.c

## Purpose
- Provides the ARM architecture exception-table fixup helper that redirects recoverable faults to their annotated recovery PCs.

## Important APIs/Data Structures
- `fixup_exception(struct pt_regs *regs)`.
- Uses `search_exception_tables(instruction_pointer(regs))` and updates `regs->ARM_pc`.
- Clears `PSR_IT_MASK` for `CONFIG_THUMB2_KERNEL` to avoid resuming with stale IT state.

## Control Flow
- On fault, the helper searches the global exception tables for the current PC.
- If a match exists, it rewrites the saved PC to the fixup target and sanitizes Thumb IT state when needed.
- The function returns a boolean-like success indicator so higher-level abort handlers can either recover or escalate.

## Dependencies
- Depends on generic exception-table support from `linux/extable.h` and register helpers from `linux/uaccess.h` / ARM pt_regs definitions.
- Integrated callers live in the ARM fault path.

## Integration Points
- Used by `fault.c` before declaring a kernel fault fatal.
- Supports fault-tolerant copy_to/from_user and probe-style accessors that annotate safe fixups.

## Risks
- Incorrect PC or IT-state fixup can convert a recoverable access fault into control-flow corruption.
- Because the file is tiny, any semantic change here immediately affects all exception-table users on ARM.

## Test/Build Signals
- Build issues are rare; runtime symptoms are kernel oopses in paths that normally rely on exception-table recovery.
