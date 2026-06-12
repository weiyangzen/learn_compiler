# Research: sources/linux/arch/mips/cavium-octeon/cpu.c

## Purpose
Initializes Octeon coprocessor-2 exception handling so lazy COP2 context restore works correctly.

## Important APIs/Data Structures
- Key functions: `cnmips_cu2_setup()`
- Data structures/types: `struct notifier_block`

## Control Flow
`cnmips_cu2_setup()` registers a notifier with `cu2_notifier()`. The notifier path enables CU2 temporarily, restores the current task COP2 state, and returns `NOTIFY_BAD` to suppress default signal delivery when the exception was handled internally.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/irqflags.h>`, `<linux/notifier.h>`, `<linux/prefetch.h>`, `<linux/ptrace.h>`, `<linux/sched.h>`, `<linux/sched/task_stack.h>`, `<asm/cop2.h>`, `<asm/current.h>`, `<asm/mipsregs.h>`, `<asm/page.h>`, `<asm/octeon/octeon.h>`
- Representative call dependencies: `cnmips_cu2_setup()` -> `cu2_notifier()`

## Integration Points
Connects generic notifier-based exception handling with Octeon COP2 context management.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `early_initcall(cnmips_cu2_setup)`.
