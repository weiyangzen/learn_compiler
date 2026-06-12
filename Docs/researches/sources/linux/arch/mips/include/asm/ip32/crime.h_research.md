# Research: sources/linux/arch/mips/include/asm/ip32/crime.h

## Purpose
Definitions for the SGI CRIME. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
Key structs include `struct sgi_crime`. The macro surface is anchored by `CRIME_BASE`, `CRIME_ID_MASK`, `CRIME_ID_IDBITS`, `CRIME_ID_IDVALUE`, `CRIME_ID_REV`, `CRIME_REV_PETTY`, `CRIME_REV_11`, `CRIME_REV_13`, `CRIME_REV_14`, `CRIME_CONTROL_MASK`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `CRIME_BASE`, `CRIME_ID_MASK`, `CRIME_ID_IDBITS`, `CRIME_ID_IDVALUE`, `CRIME_ID_REV`, `CRIME_REV_PETTY`, `CRIME_REV_11`, `CRIME_REV_13`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
SGI IP32 platform code uses these constants to program CRIME/MACE blocks and route interrupts.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 158 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
