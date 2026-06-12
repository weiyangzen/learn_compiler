# Research: sources/linux/arch/arm/include/asm/mtd-xip.h

## Purpose
MTD primitives for XIP support. Architecture specific functions

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ARM_MTD_XIP_H__`, `xip_iprefetch`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `mach/mtd-xip.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.

## Test/Build Signals
- Header guard `__ARM_MTD_XIP_H__` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
