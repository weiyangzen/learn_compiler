# Research: sources/linux/arch/xtensa/variants/test_mmuhifi_c3/include/variant/core.h

## Purpose
This header is the generated hardware-configuration contract for the `test_mmuhifi_c3` Xtensa core. It exposes ISA features, cache geometry, interrupt wiring, exception vectors, and MMU properties so kernel and HAL code can compile against the exact processor variant.

## Important APIs/Data Structures
- ISA capability macros such as `XCHAL_HAVE_WINDOWED`, `XCHAL_HAVE_DENSITY`, `XCHAL_HAVE_THREADPTR`, `XCHAL_HAVE_CP`, and `XCHAL_HAVE_HIFI2`.
- Identity and build macros such as `XCHAL_CORE_ID`, `XCHAL_HW_CONFIGID0/1`, and version markers.
- Cache and memory-system macros covering line sizes, associativity, coherence, and PIF presence.
- Interrupt/exception metadata including `XCHAL_NUM_INTERRUPTS`, per-interrupt level/type macros, vector addresses, and timer assignments.
- MMU/TLB macros such as `XCHAL_HAVE_PTP_MMU`, `XCHAL_MMU_ASID_BITS`, and ring counts.

## Control Flow
The file is configuration data rather than executable logic:
- Unprivileged and privileged sections are separated by `#ifndef XTENSA_HAL_NON_PRIVILEGED_ONLY`, allowing restricted consumers to exclude supervisory-only information.
- Kernel and HAL code use `#if XCHAL_HAVE_*` tests to compile feature-specific paths.
- Vector and interrupt macros provide lookup-style constants instead of runtime discovery.

## Dependencies
- Consumed by Xtensa architecture code and HAL headers that expect the `XCHAL_*` naming scheme.
- Some constants reference external symbolic values such as `XTHAL_INTTYPE_EXTERN_LEVEL` and `XTHAL_TIMER_UNCONFIGURED`, which must come from other Xtensa headers.
- Closely related to the paired `tie.h` and `tie-asm.h` for optional/TIE state, but this file covers the broader core.

## Integration Points
- Drives conditional compilation for cache management, exception setup, interrupt routing, and MMU code paths.
- The Linux Xtensa port depends on these vector addresses and feature bits when building low-level entry code for this core.
- Tooling or debug support can also use the config IDs and version fields to correlate software with generated hardware.

## Risks
- These constants define ABI-level hardware expectations; any mismatch with the actual synthesized core can break boot, interrupt handling, or MMU behavior.
- The file mixes user-visible and privileged constants, so misuse in the wrong build context could expose unsupported assumptions.
- Generated vector addresses and interrupt tables are brittle: downstream code often assumes they are exact.

## Test/Build Signals
- Build success for Xtensa architecture code is the main signal that required capability macros are present.
- Runtime validation would come from successful boot, interrupt delivery, cache/MMU operation, and use of HiFi2/CP features on the target core.
- There are no direct tests in this file; errors usually surface as compile-time feature mismatches or early-boot failures.
