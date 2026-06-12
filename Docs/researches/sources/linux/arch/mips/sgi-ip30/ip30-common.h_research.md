# Research: sources/linux/arch/mips/sgi-ip30/ip30-common.h

## Purpose
Defines shared IP30 IRQ constants and SMP helper prototypes. Rather than executing code itself, it centralizes shared declarations such as `__IP30_COMMON_H`, `IP30_POWER_IRQ`, `IP30_HEART_L0_IRQ`, `IP30_HEART_L1_IRQ`, `IP30_HEART_L2_IRQ` so nearby compilation units stay consistent.

## Important APIs/Data Structures
Key declarations are `__IP30_COMMON_H`, `IP30_POWER_IRQ`, `IP30_HEART_L0_IRQ`, `IP30_HEART_L1_IRQ`, `IP30_HEART_L2_IRQ`, `IP30_HEART_TIMER_IRQ`, `ip30_install_ipi`, `ip30_per_cpu_init`. The header also exposes shared structures such as `platform state containers` when neighboring files need common type definitions.

## Control Flow
There is no executable control flow in the header itself. Compilation units include it, consume the shared declarations, and then drive the real runtime paths elsewhere.

## Dependencies
Direct dependencies include `local platform headers`. Its consumers depend on the declarations staying aligned with the neighboring `.c` files that implement them.

## Integration Points
This file integrates with the rest of the kernel because neighboring platform files include it to share prototypes, macros, and common state layout.

## Risks
Header drift is risky because declaration mismatches can compile cleanly and still break ABI, init ordering, or call signatures elsewhere.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `platform headers`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
