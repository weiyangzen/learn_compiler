# Research: sources/linux/arch/xtensa/include/asm/flat.h

## Purpose
Defines Xtensa FLAT binary relocation helpers for nommu userspace loaders.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `get_unaligned`, `put_unaligned`.
- Important macros/constants include `__ASM_XTENSA_FLAT_H`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `linux/unaligned.h`.

## Integration Points
- Integration happens through declarations and constants consumed by adjacent architecture-specific source files.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/unaligned.h`.
- Compile-time behavior is steered by local macros such as `__ASM_XTENSA_FLAT_H`.
