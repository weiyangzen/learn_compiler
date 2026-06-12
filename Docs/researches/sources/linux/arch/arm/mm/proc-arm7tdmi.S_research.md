# Research: sources/linux/arch/arm/mm/proc-arm7tdmi.S

## Purpose
Provides a minimal noMMU processor description for ARM7TDMI-class systems and several compatible SoCs whose memory-management hooks are effectively stubs.

## Important APIs/Data Structures
- Stub runtime hooks: `cpu_arm7tdmi_proc_init`, `cpu_arm7tdmi_do_idle`, `cpu_arm7tdmi_dcache_clean_area`, `cpu_arm7tdmi_switch_mm`, `cpu_arm7tdmi_proc_fin`, and `cpu_arm7tdmi_reset`.
- `arm7tdmi_proc_info` macro emits multiple CPU/SoC descriptors.
- `define_processor_functions arm7tdmi, dabort=v4t_late_abort, pabort=legacy_pabort, nommu=1`.

## Control Flow
- Every runtime hook is effectively a `ret`, reflecting the lack of MMU-driven management on this core family.
- `__arm7tdmi_setup()` is also a no-op that simply returns to the generic boot code.
- The main work of the file is declarative: it emits `proc_info` descriptors for ARM7TDMI, Triscend, Atmel, Samsung, and NETARM-style IDs with appropriate HWCAP combinations.

## Dependencies
- Shared macro support from `proc-macros.S`.
- No page-table helper-table dependencies; the `proc_info` records leave those slots empty.

## Integration Points
- Used by the CPU-detection path to map a set of old ARM7-derived IDs to a single minimal runtime behavior.
- Integrates with noMMU abort flow through `legacy_pabort`.

## Risks
- Because the runtime hooks are stubs, platform-specific requirements outside this minimal contract must be handled elsewhere.
- The broad set of compatible IDs increases the risk of overmatching a variant that really needed extra setup.

## Test/Build Signals
- Build validation is the successful generation of all `proc_info` descriptors.
- Runtime validation is largely early boot success on ARM7TDMI-style nommu boards.
