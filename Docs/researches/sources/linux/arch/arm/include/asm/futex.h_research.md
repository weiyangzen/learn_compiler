# Research: sources/linux/arch/arm/include/asm/futex.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for futex.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `futex_atomic_cmpxchg_inatomic`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_ARM_FUTEX_H`, `__futex_atomic_ex_table`, `__futex_atomic_op`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `futex_atomic_cmpxchg_inatomic` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/futex.h`, `linux/uaccess.h`, `asm/errno.h`, `linux/preempt.h`, `asm/domain.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `futex_atomic_cmpxchg_inatomic`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ASM_ARM_FUTEX_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
