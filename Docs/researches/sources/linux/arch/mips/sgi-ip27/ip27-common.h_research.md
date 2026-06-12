# Research: sources/linux/arch/mips/sgi-ip27/ip27-common.h

## Purpose
Collects shared IP27 constants and cross-file prototypes used by the Origin platform code. Rather than executing code itself, it centralizes shared declarations such as `__IP27_COMMON_H` so nearby compilation units stay consistent.

## Important APIs/Data Structures
Key declarations are `__IP27_COMMON_H`, `cpu_node_probe`, `hub_rt_clock_event_init`, `hub_rtc_init`, `install_cpu_nmi_handler`, `install_ipi`, `ip27_be_init`. The header also exposes shared structures such as `platform state containers` when neighboring files need common type definitions.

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
