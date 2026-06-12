# Research: sources/linux/arch/arc/mm/extable.c

## Purpose
Implements ARC exception-table fixup handling for recoverable kernel faults, especially user-copy faults.

## Important APIs/Data Structures
- `fixup_exception(struct pt_regs *regs)` is the only API.
- Uses `struct exception_table_entry` returned by `search_exception_tables()`.

## Control Flow
- Looks up the current instruction pointer in the kernel exception tables.
- If a fixup entry is found, rewrites `regs->ret` to the fixup PC and reports success.
- Otherwise returns failure so callers escalate.

## Dependencies
- Depends on generic exception-table infrastructure and `instruction_pointer(regs)` accessors.

## Integration Points
- Used by `traps.c` and `fault.c` before declaring kernel faults fatal.
- Underpins safe recovery from `copy_to_user`/`copy_from_user` style faults.

## Risks
- The fixup target must match the faulting instruction semantics; bad extable metadata can hide real corruption or misresume execution.

## Test/Build Signals
- Runtime signal is successful recovery from intentional kernel uaccess faults.
- Link/build signal is minimal because the function is small and directly referenced by trap/fault code.
