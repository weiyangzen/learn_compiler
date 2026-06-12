# Research: sources/linux/arch/um/kernel/smp.c

## Purpose
- Implements UML's kernel-side SMP bring-up, IPI dispatch, and CPU state transitions.

## Important APIs/Data Structures
- Notable file-scope state: `static int cpu_states[NR_CPUS];`, `int uml_ncpus = 1;`.
- Exported symbols/hooks: `EXPORT_SYMBOL(uml_curr_cpu);`.

## Control Flow
- IPI send functions call the host-side `os_send_ipi()` backend, while `uml_ipi_handler()` demultiplexes reschedule, call-function, and stop vectors back into generic SMP helpers.
- `smp_prepare_cpus()` and `__cpu_up()` coordinate host-thread creation and the secondary CPU bootstrap state machine.

## Dependencies
- Direct includes reference: `<linux/sched.h>`, `<linux/sched/task.h>`, `<linux/sched/task_stack.h>`, `<linux/module.h>`, `<linux/processor.h>`, `<linux/threads.h>`, `<linux/cpu.h>`, `<linux/hardirq.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 242 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
