# Research: sources/linux/arch/powerpc/include/asm/fadump.h

## Purpose
Exposes the public firmware-assisted dump control surface to the rest of the PowerPC kernel.

## Important APIs/data structures
When `CONFIG_FA_DUMP` is enabled, the header exports `crashing_cpu`, `is_fadump_memory_area()`, `setup_fadump()`, `is_fadump_active()`, `should_fadump_crash()`, `crash_fadump()`, `fadump_cleanup()`, `fadump_setup_param_area()`, and `fadump_append_bootargs()`. It also declares `early_init_dt_scan_fw_dump()`, `fadump_reserve_mem()`, and optional `fadump_cma_init()`. Disabled configs receive safe stubbed no-op versions of most entry points.

## Control flow
Crash paths can ask whether fadump is active or appropriate, then invoke `crash_fadump()`. Boot-time code can reserve dump memory, parse DT dump nodes, initialize CMA-backed support, and append fadump-specific boot arguments. When the feature is disabled, those decisions trivially return inactive.

## Dependencies
Depends on config symbols `CONFIG_FA_DUMP`, `CONFIG_PRESERVE_FA_DUMP`, and `CONFIG_CMA`, and on `struct pt_regs` from includers.

## Integration points
Used by panic/crash handling, early boot DT scanning, and memory-reservation code.

## Risks
The stubbed API keeps callers simple but means feature presence is entirely runtime/config dependent. Crash-path callers must respect `should_fadump_crash()` or they can attempt unsupported dump flows.

## Test/build signals
Build signals include both fadump-enabled and stubbed kernels compiling. Runtime confidence comes from reservation, bootarg, and crash-dump capture behavior on supported systems.
