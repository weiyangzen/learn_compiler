# Research: sources/linux/arch/x86/include/asm/kasan.h

## Purpose
Defines the x86 KASAN shadow-memory layout and declares early/init-time helpers for shadow setup.

## Important APIs/Data Structures
- Exported or inline routines: `kasan_early_init`, `kasan_init`, `kasan_populate_shadow_for_vaddr`
- Important macros/constants: `_ASM_X86_KASAN_H`, `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_SHADOW_START`, `KASAN_SHADOW_END`

## Control Flow
Boot code calls `kasan_early_init()`, later `kasan_init()`, and may populate shadow for a virtual range through the declared helper; unsupported builds get stubbed no-ops.

## Dependencies
- Direct includes: `<linux/const.h>`.
- Build signal from the file itself: approximately 41 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used during x86 boot-memory initialization and by generic KASAN code that needs architecture-specific shadow-space constants.

## Risks
Shadow-space placement is architecture memory-layout policy. Wrong offsets or sizing break sanitization or overlap valid kernel virtual space.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
