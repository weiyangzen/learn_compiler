# Research: sources/linux/arch/arm/mm/proc-v7m.S

## Purpose
This file provides the ARMv7-M / Cortex-M processor backend for the 32-bit ARM Linux port. Because v7-M is nommu-oriented, most routines are stubs, while the substantive logic is concentrated in `__v7m_setup` and the Cortex-M7 cache-specific helpers.

## Important APIs/Data Structures
- Exported entry points include `cpu_v7m_proc_init`, `cpu_v7m_proc_fin`, `cpu_v7m_reset`, `cpu_v7m_do_idle`, `cpu_v7m_dcache_clean_area`, `cpu_v7m_switch_mm`, and optional suspend hooks.
- Cortex-M7-specific helpers `cpu_cm7_dcache_clean_area` and `cpu_cm7_proc_fin` implement SCB cache-control register access.
- `__v7m_setup` and `__v7m_cm7_setup` populate SCB state, exception priorities, stack/control-mode settings, and optional cache invalidation.
- The `__v7m_proc` macro emits `proc_info` records for generic ARMv7-M and concrete Cortex-M55/M33/M7/M4/M3 matches.

## Control Flow
- Generic runtime entry points mostly return immediately because there is no MMU and little per-call processor state to manage.
- `__v7m_cm7_setup` seeds `r8` with cache-enable bits and branches into `__v7m_setup_cont`; `__v7m_setup` seeds `r8` with zero and uses the same continuation.
- The setup continuation programs the vector table base, enables Usage/Bus/Mem faults, lowers SVC and PendSV priorities, temporarily patches the SVC vector to switch execution context, sets thread-mode privilege control, invalidates caches when needed, and updates the SCB CCR including stack-alignment guarantees.
- The bottom of the file defines processor-function aliases for generic `v7m` and `cm7` processor tables and emits the `proc_info` records that select which setup path is used.

## Dependencies
- Depends on `proc-macros.S`, `<asm/v7m.h>`, and assembler macros like `dcache_line_size` and `define_processor_functions`.
- Controlled by `CONFIG_ARM_CPU_SUSPEND` and by CPU matching in the generated `proc_info` table.
- Uses SCB register offsets such as `V7M_SCB_VTOR`, `V7M_SCB_SHCSR`, and `V7M_SCB_CCR` from the ARM headers.

## Integration Points
- The symbols are surfaced to C through [`sources/linux/arch/arm/mm/proc.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/proc.c).
- The emitted `proc_info` entries participate in normal ARM CPU detection during nommu boot.
- Cortex-M7 cache helper selection depends on the `cache_fns` and `proc_fns` fields embedded in those `proc_info` records.

## Risks
- The temporary SVC-vector rewriting is delicate: it assumes writable vector storage and correct exception return behavior.
- The file mixes truly generic v7-M stubs with Cortex-M7 cache handling, so incorrect `proc_info` selection could silently skip required cache maintenance.
- Because most routines are trivial, regressions tend to cluster in the setup path and may only appear at very early boot time.

## Test/Build Signals
- Successful assembly for nommu ARMv7-M targets and correct linkage of `proc_info` records are the main build signals.
- Runtime validation is booting Cortex-M class systems, correct exception setup, and working cache control on M7-class parts.
- There are no file-local tests; failures show up as boot/setup faults or broken cache behavior on M7 systems.

