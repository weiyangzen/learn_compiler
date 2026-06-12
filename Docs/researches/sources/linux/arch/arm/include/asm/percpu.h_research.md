# Research: sources/linux/arch/arm/include/asm/percpu.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for percpu.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `set_my_cpu_offset`, `volatile`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_ARM_PERCPU_H_`, `__my_cpu_offset`, `set_my_cpu_offset`.
- Extern symbols referenced or declared here include `smp_on_up`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, `CONFIG_CPU_V6`, `CONFIG_ARM_HAS_GROUP_RELOCS`, `CONFIG_ARM_MODULE_PLTS`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `set_my_cpu_offset`, `volatile`; these paths emit low-level instructions like `mcr`, `mrc` directly at the call site.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `asm/insn.h`, `asm-generic/percpu.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`, `CONFIG_CPU_V6`, `CONFIG_ARM_HAS_GROUP_RELOCS`, `CONFIG_ARM_MODULE_PLTS`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `smp_on_up`, `set_my_cpu_offset`, `volatile`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `_ASM_ARM_PERCPU_H_` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `__always_inline`.
- There are 4 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
