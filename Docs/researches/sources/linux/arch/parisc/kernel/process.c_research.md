# Research: sources/linux/arch/parisc/kernel/process.c

## Purpose
Implements PARISC process-lifecycle hooks: reboot/poweroff, idle behavior, thread cloning state, and wait-channel lookup.

## Important APIs/Data Structures
- Functions: `machine_restart()`, `machine_power_off()`, `machine_halt()`, `flush_thread()`, `arch_cpu_idle_dead()`, `arch_cpu_idle()`, `parisc_idle_init()`, `copy_thread()`, `__get_wchan()`.
- Key data structures: `struct pt_regs`, `struct unwind_frame_info`.
- Notable macros/constants: `COMMAND_GLOBAL`, `CMD_RESET`.

## Control Flow
Platform control paths notify chassis or firmware, disable interrupts where needed, and then transfer control to PDC or polling loops. Thread creation branches between kernel-thread and user-thread setup, seeds `p->thread.regs`, and leaves the final return path to assembly helpers such as `child_return` and `ret_from_kernel_thread`.

## Dependencies
- Direct header dependencies include `<linux/elf.h>`, `<linux/errno.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/fs.h>`, `<linux/cpu.h>`, `<linux/module.h>`, `<linux/personality.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Exports symbols to the wider kernel: `pm_power_off`, `running_on_qemu`.
- Registers initialization hooks through `arch_initcall(parisc_idle_init)`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `COMMAND_GLOBAL`, `CMD_RESET`, so table or mask drift can be high impact.

## Test/Build Signals
- Build/runtime hook signal: `arch_initcall(parisc_idle_init)` is present in the source.
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
