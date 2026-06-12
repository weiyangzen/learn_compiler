# Research: sources/linux/arch/arm/include/asm/cputype.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for cputype.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `read_cpuid_ext`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_CPUTYPE_H`, `CPUID_ID`, `CPUID_CACHETYPE`, `CPUID_TCM`, `CPUID_TLBTYPE`, `CPUID_MPUIR`, `CPUID_MPIDR`, `CPUID_REVIDR`, and 68 more.
- Extern symbols referenced or declared here include `processor_id`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CPU_V7M`, `CONFIG_CPU_CP15`, `CONFIG_CPU_XSC3`, `CONFIG_CPU_XSCALE`, `CONFIG_CPU_MOHAWK`, `CONFIG_CPU_PJ4`, and 1 more, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `read_cpuid_ext`; these paths emit low-level instructions like `mrc` directly at the call site.

## Dependencies
- Direct includes are `linux/stringify.h`, `linux/kernel.h`, `asm/io.h`, `asm/v7m.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CPU_V7M`, `CONFIG_CPU_CP15`, `CONFIG_CPU_XSC3`, `CONFIG_CPU_XSCALE`, `CONFIG_CPU_MOHAWK`, `CONFIG_CPU_PJ4`, and 1 more.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `processor_id`, `read_cpuid_ext`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_CPUTYPE_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `WARN_ON_ONCE`, `__attribute_const__`.
- There are 7 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
