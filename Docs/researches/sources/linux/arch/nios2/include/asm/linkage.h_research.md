# Research: sources/linux/arch/nios2/include/asm/linkage.h

## Purpose
This header provides assembly alignment and linkage glue shared with generic kernel macros for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `_ASM_NIOS2_LINKAGE_H`, `__ALIGN`, `__ALIGN_STR`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- This header integrates with the surrounding Nios II kernel sources through direct inclusion.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_ASM_NIOS2_LINKAGE_H`, `__ALIGN`, `__ALIGN_STR` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
