# Research: sources/linux/arch/mips/include/asm/sibyte/sentosa.h

## Purpose
This is a small board-description header for the Sibyte Sentosa and Rhone platforms. It exposes the board name string and a minimal set of board-local chip-select/GPIO assignments needed by platform support code.

## Important APIs/Data Structures
The header defines no functions or structs. Its substantive API is a handful of configuration-dependent macros: `SIBYTE_BOARD_NAME` for `CONFIG_SIBYTE_SENTOSA` or `CONFIG_SIBYTE_RHONE`, Rhone-specific LED bus-chip-select and physical address constants, and `K_GPIO_DBG_LED` for the debug LED GPIO line.

## Control Flow
All behavior is compile-time. Preprocessor guards choose which board name is exported and whether Rhone-specific LED bus wiring is described. There is no runtime decision logic in the file itself.

## Dependencies
The header includes `<asm/sibyte/sb1250.h>` and `<asm/sibyte/sb1250_int.h>`, so it assumes the broader Sibyte SoC register and interrupt definitions are already available. Its own content also depends on `CONFIG_SIBYTE_SENTOSA` and `CONFIG_SIBYTE_RHONE`.

## Integration Points
Board setup code, platform banners, LED control code, and GPIO initialization paths can include this header to map generic board support actions onto Sentosa/Rhone-specific identifiers and addresses. Because the file is tiny, its main integration role is to centralize those “which board am I on?” constants.

## Risks
The main risk is silent mismatch between Kconfig selection and actual hardware wiring. If the wrong board option is selected, both the human-visible board name and any LED address mapping become wrong. Since the file carries very little redundancy, mistakes are unlikely to be caught until hardware bring-up.

## Test/Build Signals
Build signal: successful compilation when one of the corresponding board configs is enabled. Runtime signals would be correct boot banner identification and successful use of the debug LED or Rhone LED chip-select wiring by platform-specific code.
