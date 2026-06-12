# Research: sources/linux/arch/arm/include/asm/domain.h

## Purpose
DOMAIN_USER   - domain 1 includes all user memory only DOMAIN_KERNEL - domain 0 includes all kernel memory only

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `get_domain`, `volatile`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_PROC_DOMAIN_H`, `DOMAIN_KERNEL`, `DOMAIN_USER`, `DOMAIN_IO`, `DOMAIN_VECTORS`, `DOMAIN_NOACCESS`, `DOMAIN_CLIENT`, `DOMAIN_MANAGER`, and 8 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_IO_36`, `CONFIG_CPU_USE_DOMAINS`, `CONFIG_CPU_SW_DOMAIN_PAN`, `CONFIG_CPU_CP15_MMU`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `get_domain`, `volatile`; these paths emit low-level instructions like `mrc`, `mcr` directly at the call site.

## Dependencies
- Direct includes are `linux/thread_info.h`, `asm/barrier.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_IO_36`, `CONFIG_CPU_USE_DOMAINS`, `CONFIG_CPU_SW_DOMAIN_PAN`, `CONFIG_CPU_CP15_MMU`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `get_domain`, `volatile`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_PROC_DOMAIN_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `__always_inline`.
- There are 4 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
