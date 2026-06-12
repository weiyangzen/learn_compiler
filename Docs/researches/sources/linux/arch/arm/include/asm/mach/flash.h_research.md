# Research: sources/linux/arch/arm/include/asm/mach/flash.h

## Purpose
Defines the ARM machine-layer interface for `flash.h`, allowing board or platform code to plug machine-specific behavior into generic ARM code.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- Important data structures include structs `mtd_partition`, `mtd_info`, `flash_platform_data`.
- Notable macros or constants include `ASMARM_MACH_FLASH_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `mtd_partition`, `mtd_info`, `flash_platform_data`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is platform-facing: machine descriptors, board support code, and early boot setup consume this interface to attach platform-specific behavior to generic ARM paths.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `ASMARM_MACH_FLASH_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
