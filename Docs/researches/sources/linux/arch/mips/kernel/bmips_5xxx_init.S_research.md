# Research: sources/linux/arch/mips/kernel/bmips_5xxx_init.S

## Purpose
Provides BMIPS5000/5200 early core initialization in assembly, including cache sizing and invalidation, cache-enable sequencing, branch-predictor and mode register setup, low-latency memory-bus configuration, and jump-target-buffer reset.

## Important APIs/Data Structures
Important entry points are `size_i_cache`, `size_d_cache`, `enable_ID`, `l1_init`, `set_other_config`, `set_branch_pred`, `set_luc`, `set_cwf_tse`, `set_clock_ratio`, `set_zephyr`, `set_llmb`, `core_init`, `clear_jump_target_buffer`, and the top-level `bmips_5xxx_init`.

## Control Flow
The code reads BMIPS CP0 configuration registers to derive cache geometry, switches between cached and uncached segments while invalidating tags, enables caches, applies multiple Broadcom-specific mode settings, clears branch-prediction structures, zeroes CP0 cause, and returns to the caller with core-local state initialized.

## Dependencies
Depends on BMIPS-specific CP0 register definitions from `asm/bmips.h`, generic MIPS assembly macros, cache opcodes, and callers such as BMIPS reset/secondary-startup vectors.

## Integration Points
Integrated into BMIPS warm-reset and SMP bring-up paths, where secondary or reset CPUs need a minimal but hardware-correct cache and mode setup before entering common kernel code.

## Risks
This is pre-C-runtime assembly that manipulates implementation-defined registers. Wrong cache geometry math, segment transitions, or Broadcom mode bits can leave the CPU executing with unusable caches or broken branch machinery.

## Test/Build Signals
Build signal is successful assembly for BMIPS targets. Runtime evidence comes from successful BMIPS warm boot and SMP secondary bring-up; failures here typically appear as very early hangs.
