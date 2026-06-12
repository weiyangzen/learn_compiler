# Research: sources/linux/arch/arm/include/asm/mcs_spinlock.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for mcs_spinlock.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_MCS_LOCK_H`, `arch_mcs_spin_lock_contended`, `arch_mcs_spin_unlock_contended`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `asm/spinlock.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_MCS_LOCK_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
