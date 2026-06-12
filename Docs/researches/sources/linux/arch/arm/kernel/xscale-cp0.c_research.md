# Research: sources/linux/arch/arm/kernel/xscale-cp0.c

## Purpose
- Handles XScale DSP/iWMMXt coprocessor access and lazy state management so undefined-instruction traps can enable or emulate CP0-style facilities per thread.

## Important APIs/Data Structures
- Key C entry points include dsp_save_state, dsp_load_state, dsp_do, dsp_notifier_block, iwmmxt_do, iwmmxt_notifier_block, xscale_cp_access_read, xscale_cp_access_write, cpu_has_iwmmxt, xscale_cp0_init.
- Important file-local types include struct thread_info.

## Control Flow
- Trap handlers decode CP0-style accesses, decide whether the current CPU exposes iWMMXt, lazily save or restore thread state, and either complete the emulation or signal failure back to the undefined-instruction path.
- Initialization registration appears through late_initcall(xscale_cp0_init);.

## Dependencies
- Direct dependencies include linux/types.h, linux/kernel.h, linux/signal.h, linux/sched.h, linux/init.h, linux/io.h, asm/thread_notify.h, asm/cputype.h.

## Integration Points
- Hooks into thread-notify and undefined-instruction infrastructure so XScale-specific coprocessor state is managed lazily across task switches and traps.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_IWMMXT.
- Initialization visibility comes from late_initcall(xscale_cp0_init);.
