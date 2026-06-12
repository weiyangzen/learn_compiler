# Research: sources/linux/arch/loongarch/include/asm/unwind.h

## Purpose
Declares the unwinder state structures and architecture callbacks used by LoongArch stack unwinding implementations.

## Important APIs/Data Structures
Key types: `unwinder_type`, `unwind_state`, `stack_info`, `task_struct`, `pt_regs`, `module`. Notable macros/constants: `GRAPH_FAKE_OFFSET`. Key entry points: `default_next_frame`, `unwind_next_frame`, `unwind_get_return_address`, `get_stack_info`, `unwind_init`, `unwind_module_init`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `default_next_frame`, `unwind_next_frame`, `unwind_get_return_address`, `get_stack_info`, `unwind_init`, `unwind_module_init`. It also declares hooks that are wired into init-time paths: `void unwind_module_init(struct module *mod, void *orc_ip, size_t orc_ip_size, void *orc, size_t orc_size);`; `static inline void unwind_module_init(struct module *mod, void *orc_ip, size_t orc_ip_size, void *orc, size_t orc_size) {}`. Behavior changes materially under configuration guards such as `CONFIG_UNWINDER_ORC`.

## Dependencies
Direct dependencies visible in this file include `linux/sched.h`, `linux/ftrace.h`, `asm/ptrace.h`, `asm/stacktrace.h`. Important configuration gates are `CONFIG_UNWINDER_ORC`.

## Integration Points
The file also hooks into boot through `void unwind_module_init(struct module *mod, void *orc_ip, size_t orc_ip_size, void *orc, size_t orc_size);`; `static inline void unwind_module_init(struct module *mod, void *orc_ip, size_t orc_ip_size, void *orc, size_t orc_size) {}`. Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_UNWINDER_ORC`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct. Because the file registers init hooks, boot logs and init sequencing are direct validation points.
