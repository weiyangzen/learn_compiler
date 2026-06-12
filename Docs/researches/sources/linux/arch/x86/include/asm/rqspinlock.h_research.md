# Research: sources/linux/arch/x86/include/asm/rqspinlock.h

## Purpose
Provides a declaration-heavy architecture header for x86 locking primitives. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `qspinlock`, `rqspinlock`
- Typedefs/aliases: `rqspinlock_t`
- Functions/helpers surfaced here: `resilient_tas_spin_lock`, `resilient_virt_spin_lock_enabled`, `resilient_virt_spin_lock`
- Notable macros/constants: `_ASM_X86_RQSPINLOCK_H`, `resilient_virt_spin_lock_enabled`, `resilient_virt_spin_lock`

## Control Flow
The header exposes entry points such as `resilient_tas_spin_lock`, `resilient_tas_spin_lock` that other x86 code calls as part of its runtime path. Inline helpers like `resilient_virt_spin_lock_enabled`, `resilient_virt_spin_lock` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_RQSPINLOCK_H`, `resilient_virt_spin_lock_enabled`, `resilient_virt_spin_lock` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/paravirt.h`, `asm-generic/rqspinlock.h`
- Data/type definitions referenced directly: `qspinlock`, `rqspinlock`
- Additional ABI markers: `rqspinlock_t`

## Integration Points
- Specializes generic kernel infrastructure by layering x86-specific constants or inline behavior on top of `asm-generic` primitives.
- Acts as the call boundary for implementation units that provide `resilient_tas_spin_lock`, `resilient_tas_spin_lock`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `qspinlock`, `rqspinlock`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere rqspinlock.h is included.
- Link/build signal: providers and callers of `resilient_tas_spin_lock`, `resilient_tas_spin_lock` must still agree on prototypes and calling convention.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
