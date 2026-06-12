# Research: sources/linux/arch/parisc/include/asm/mmu_context.h

## Purpose
Architecture header that defines PARISC architecture-specific constants, declarations, inline helpers, and ABI-visible layouts.

## Important APIs/Data Structures
Named structures: `struct mm_struct`. Defined inline/local routines: `init_new_context`, `destroy_context`, `__space_to_prot`, `load_context`, `activate_mm`. Important macros/constants: `init_new_context`, `destroy_context`, `switch_mm_irqs_off`, `activate_mm`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_TLB_PTLOCK`.

## Dependencies
Direct include dependencies: `linux/mm.h`, `linux/sched.h`, `linux/atomic.h`, `linux/spinlock.h`, `asm-generic/mm_hooks.h`, `asm-generic/mmu_context.h`. Behavior/layout depends on config guards such as `CONFIG_TLB_PTLOCK`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_TLB_PTLOCK` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
