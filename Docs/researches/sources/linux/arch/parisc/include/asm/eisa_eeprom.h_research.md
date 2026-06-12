# Research: sources/linux/arch/parisc/include/asm/eisa_eeprom.h

## Purpose
Architecture header that defines PARISC architecture-specific constants, declarations, inline helpers, and ABI-visible layouts.

## Important APIs/Data Structures
Named structures: `struct eeprom_header`, `struct eeprom_eisa_slot_info`. Important macros/constants: `ASM_EISA_EEPROM_H`, `HPEE_MAX_LENGTH`, `HPEE_SLOT_INFO`, `HPEE_SLOT_INFO_EMBEDDED`, `HPEE_SLOT_INFO_VIRTUAL`, `HPEE_SLOT_INFO_NO_READID`, `HPEE_SLOT_INFO_DUPLICATE`, `HPEE_SLOT_FEATURES_ENABLE`, `HPEE_SLOT_FEATURES_IOCHK`, `HPEE_SLOT_FEATURES_CFG_INCOMPLETE`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
