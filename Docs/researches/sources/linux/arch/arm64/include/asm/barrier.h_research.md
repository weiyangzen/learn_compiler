# Research: sources/linux/arch/arm64/include/asm/barrier.h

## Purpose
Provides the arm64 memory-ordering, speculation, event, wait, and synchronization barrier primitives that generic locking, MMIO, and scheduler code build on.

## Important APIs/Data Structures
- Functions and entry points: `array_index_mask_nospec`, `volatile`.
- Important macros/constants: `__ASM_BARRIER_H`, `__nops`, `nops`, `sev`, `wfe`, `wfet`, `wfi`, `wfit`, `isb`, `dmb`, ....

## Control Flow
The file is mostly inline assembly wrappers, but it also contains small decision points such as `tsb_csync()` using a capability check to issue an extra trace sync barrier for affected CPUs, and `array_index_mask_nospec()` combining compare-plus-`csdb()` to harden bounds checks against speculation.

## Dependencies
- Direct header dependencies: `<linux/kasan-checks.h>`, `<asm/alternative-macros.h>`, `<asm-generic/barrier.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_PSEUDO_NMI`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Included broadly by atomic code, MMIO helpers, interrupt masking, and generic barrier wrappers. The alternative machinery lets barrier implementations change when CPU capabilities such as SB or relaxed GIC sync are present.

## Risks
Barrier bugs do not usually fail fast; they surface as timing-dependent races, stale data visibility, or speculation holes. Any change here has architecture-wide impact.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_PSEUDO_NMI`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
