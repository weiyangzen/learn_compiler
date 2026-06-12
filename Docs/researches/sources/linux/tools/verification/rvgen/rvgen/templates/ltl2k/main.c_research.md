# Research: sources/linux/tools/verification/rvgen/rvgen/templates/ltl2k/main.c

## Purpose
C template for generated LTL runtime-verification monitors in the kernel.

## Important APIs/data structures
Defines atom fetch/init helpers, tracepoint handler placeholders, monitor registration metadata, and module init/exit functions.

Observed top-level signals: `#define MODULE_NAME "%%MODEL_NAME%%"`, `static void ltl_atoms_fetch(struct task_struct *task, struct ltl_monitor *mon)`, `static void ltl_atoms_init(struct task_struct *task, struct ltl_monitor *mon, bool task_creation)`.

## Control flow
Initialization registers the monitor, initializes per-task atom state, and attaches tracepoints. Event handlers update atoms; the LTL engine computes next states from generated code.

## Dependencies
Uses Linux tracepoint/ftrace/module/runtime-verification headers, `rv/instrumentation.h`, `rv_trace.h`, and generated `<model>.h` / `<model>_trace.h`.

## Integration points
Filled by `ltl2k.py` with atom initialization and model-specific skeletons.

## Risks
The template intentionally includes placeholder atom values and tracepoint handlers that require manual completion. Incorrect atom initialization changes monitor semantics.

## Test/build signals
Generated code should compile after tracepoint skeleton completion and should pass runtime RV module load/unload checks.
