# Research: sources/linux/arch/parisc/kernel/unwind.c

## Purpose
Implements the PARISC unwind-table registry and stack-unwinding engine used by diagnostics and wait-channel lookup.

## Important APIs/Data Structures
- Functions: `find_unwind_entry_in_table()`, `find_unwind_entry()`, `cmp_unwind_table_entry()`, `unwind_table_remove()`, `unwind_init()`, `pc_is_kernel_fn()`, `unwind_special()`, `unwind_frame_regs()`, `unwind_frame_init_from_blocked_task()`, `unwind_once()`, `unwind_to_user()`, `return_address()`.
- Key data structures: `struct unwind_table`, `struct unwind_table_entry`, `struct pt_regs`, `struct task_struct`, `struct unwind_frame_info`.
- Notable macros/constants: `dbg`, `KERNEL_START`, `ALIGNMENT_OK`, `get_parisc_stackpointer`.

## Control Flow
Boot imports the linker-provided `.PARISC.unwind` section, then runtime unwinding looks up the current IP in kernel or dynamic unwind tables, decodes frame growth and saved-RP patterns, handles special frames such as interrupts and context switches, and falls back to heuristic stack scanning when no unwind metadata exists.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/sched.h>`, `<linux/slab.h>`, `<linux/sort.h>`, `<linux/sched/task_stack.h>`, `<linux/uaccess.h>`, `<asm/assembly.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Fallback unwinding without metadata is explicitly heuristic and can be wrong, especially outside core kernel text.
- Instruction-pattern decoding is sensitive to compiler/code-generation changes.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `dbg`, `KERNEL_START`, `ALIGNMENT_OK`, `get_parisc_stackpointer`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
