# Research: sources/linux/arch/parisc/include/asm/processor.h

## Purpose
Architecture header that defines PARISC CPU/thread/task layout definitions and core processor entry declarations.

## Important APIs/Data Structures
Named structures: `struct rlimit`, `struct system_cpuinfo_parisc`, `struct pdc_model`, `struct cpuinfo_parisc`, `struct parisc_device`, `struct thread_struct`, `struct pt_regs`, `struct task_struct`. Named enums: `enum cpu_type`. Typedefs/aliases: `elf_caddr_t`. Primary exported declarations: `mmap_upper_limit`, `calc_max_stack_size`, `DECLARE_PER_CPU`, `show_trace`, `get_user`, `__get_wchan`, `toc_handler`, `do_cpu_irq_mask`, `parisc_clockevent_init`, `handle_interruption`. Important macros/constants: `HAVE_ARCH_PICK_MMAP_LAYOUT`, `TASK_SIZE_OF`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `DEFAULT_TASK_SIZE32`, `DEFAULT_MAP_BASE32`, `DEFAULT_TASK_SIZE`, `DEFAULT_MAP_BASE`, `STACK_TOP`, `STACK_TOP_MAX`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_PA8X00`.

## Dependencies
Direct include dependencies: `linux/threads.h`, `linux/irqreturn.h`, `asm/assembly.h`, `asm/prefetch.h`, `asm/hardware.h`, `asm/pdc.h`, `asm/ptrace.h`, `asm/types.h`, `asm/percpu.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_PA8X00`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_PA8X00` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
