# Research: sources/linux/arch/sparc/kernel/hvtramp.S

## Purpose
Defines the sun4v secondary-CPU startup trampoline that executes directly under the hypervisor with physical addressing. It installs permanent MMU mappings, initializes privileged CPU state, switches into the kernel environment, and calls the normal SMP bring-up path.

## Important APIs/Data Structures
- Main symbol is `hv_cpu_startup`, bounded by `hv_cpu_startup_end`.
- Consumes a hypervisor trampoline descriptor via offsets such as `HVTRAMP_DESCR_CPU`, `HVTRAMP_DESCR_NUM_MAPPINGS`, `HVTRAMP_DESCR_MAPS`, and `HVTRAMP_DESCR_THREAD_REG`.
- Calls into `init_irqwork_curcpu()`, `hard_smp_processor_id()`, `sun4v_register_mondo_queues()`, `init_cur_cpu_trap()`, and `smp_callin()`.

## Control Flow
- Initialize global level, `%pil`, window state, `%tl`, and trap base.
- Record the CPU id and fault-info pointers into scratchpad registers.
- Iterate over descriptor mappings, issuing `HV_FAST_MMU_MAP_PERM_ADDR` for each, then configure the fault area and enable the MMU.
- After the post-enable branch, initialize `%fprs`, primary/secondary contexts, `%g6`, `%g4`, and the initial stack pointer from the thread register.
- Register IRQ work and mondo queues, initialize current-CPU trap state, enable interrupts in `%pstate`, and call `smp_callin()`. If that ever returns, fall into `cpu_panic()` and then an infinite loop.

## Dependencies
- Depends on the sun4v MMU/hypervisor ABI, scratchpad register layout, and thread-info/trap setup code.
- Coupled to the descriptor format in `<asm/hvtramp.h>`.

## Integration Points
- Boot bridge between hypervisor CPU-start service and the normal SPARC64 SMP initialization path.
- Early registration of mondo queues links directly into the IRQ subsystem.

## Risks
- Runs before a normal kernel execution context exists; PROM services and most generic helpers are unavailable.
- Any mistake in mapping descriptors, `%g6` setup, or stack derivation kills secondary CPU bring-up.

## Test/Build Signals
- Build signal is successful assembly and bounded trampoline image generation.
- Runtime signals are successful secondary CPU online transitions and absence of `cpu_panic()` fallback during sun4v SMP boot.
