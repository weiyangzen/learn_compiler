# Research: sources/linux/include/dt-bindings/watchdog/aspeed-wdt.h

## Purpose
Defines device-tree watchdog reset mask constants for ASPEED watchdog reset mask constants. These constants name reset targets that can be selected in watchdog reset-controller properties.

## Important APIs/data structures
The public surface is a set of watchdog reset bit constants, with representative entries `AST2500_WDT_RESET_CPU`, `AST2500_WDT_RESET_COPROC`, `AST2500_WDT_RESET_SDRAM`, `AST2500_WDT_RESET_AHB`, `AST2500_WDT_RESET_I2C`, `AST2500_WDT_RESET_MAC0`, `AST2500_WDT_RESET_MAC1`, `AST2500_WDT_RESET_GRAPHICS`, `AST2500_WDT_RESET_USB2_HOST_HUB`, `AST2500_WDT_RESET_USB_HOST`, `AST2500_WDT_RESET_HID_EHCI`, `AST2500_WDT_RESET_VIDEO`, `AST2500_WDT_RESET_HAC`, `AST2500_WDT_RESET_LPC`. Prefix groups cover AST2500, AST2600, and AST2700 reset targets.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated by ASPEED watchdog/reset-controller bindings where DTS reset masks select which hardware blocks are reset by watchdog action.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
