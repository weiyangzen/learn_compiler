# Research: sources/linux/arch/um/kernel/stacktrace.c

## Purpose
- Hooks UML into the generic stacktrace API by walking kernel stacks and collecting reliable return addresses.

## Important APIs/Data Structures
- Exported symbols/hooks: `EXPORT_SYMBOL_GPL(save_stack_trace);`, `EXPORT_SYMBOL_GPL(save_stack_trace_tsk);`.

## Control Flow
- `save_stack_trace()` and `save_stack_trace_tsk()` delegate into `__save_stack_trace()`, which uses UML stacktrace ops to walk frames and collect addresses through `save_addr()`.

## Dependencies
- Direct includes reference: `<linux/kallsyms.h>`, `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/stacktrace.h>`, `<linux/module.h>`, `<linux/uaccess.h>`, `<asm/stacktrace.h>`.
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 75 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
