# Research: sources/linux/arch/arm/include/asm/current.h

## Purpose
Defines how ARM code retrieves the current task pointer, with fast paths that depend on thread-pointer registers and SMP configuration.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `get_current`.
- Important data structures include structs `task_struct`.
- Notable macros or constants include `_ASM_ARM_CURRENT_H`, `current`.
- Extern symbols referenced or declared here include `__current`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CURRENT_POINTER_IN_TPIDRURO`, `CONFIG_SMP`, `CONFIG_CPU_V6`, `CONFIG_ARM_HAS_GROUP_RELOCS`, `CONFIG_ARM_MODULE_PLTS`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `get_current`; these paths emit low-level instructions like `mrc` directly at the call site.

## Dependencies
- Direct includes are `asm/insn.h`.
- Struct-level dependencies visible here include `task_struct`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CURRENT_POINTER_IN_TPIDRURO`, `CONFIG_SMP`, `CONFIG_CPU_V6`, `CONFIG_ARM_HAS_GROUP_RELOCS`, `CONFIG_ARM_MODULE_PLTS`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `__current`, `get_current`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `_ASM_ARM_CURRENT_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `__attribute_const__`, `__always_inline`.
- There are 5 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
