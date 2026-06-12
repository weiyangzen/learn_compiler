# Research: sources/linux/arch/mips/include/asm/hpet.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Exported entry points include `setup_hpet_timer()`. The macro surface is anchored by `HPET_MMAP_SIZE`, `HPET_ID`, `HPET_PERIOD`, `HPET_CFG`, `HPET_STATUS`, `HPET_COUNTER`, `HPET_Tn_CFG`, `HPET_Tn_CMP`, `HPET_Tn_ROUTE`, `HPET_T0_IRS`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `setup_hpet_timer()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_RS780_HPET`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 74 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
