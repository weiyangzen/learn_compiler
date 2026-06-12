# Research: sources/linux/drivers/usb/chipidea/bits.h

## Purpose
`bits.h` centralizes ChipIdea register bit definitions for the shared core, device, host, and OTG code.

## Important APIs/Data Structures
The header defines masks for identification registers (`TAG`, `REVISION`, `VERSION`, `CIVERSION`), capability registers (`DCCPARAMS_*`, `HCCPARAMS_LEN`), command/status/interrupt registers (`USBCMD_*`, `USBi_*`), device address, TT control, burst size, port status/control, device LPM control, OTG status/control, USB mode, endpoint control, and PHY interface encodings (`PTS_UTMI`, `PTS_ULPI`, `PTS_SERIAL`, `PTS_HSIC`).

## Control Flow
There is no executable control flow. The macros are used by inline register helpers in `ci.h` and implementation code to read, write, clear, and test hardware bits.

## Dependencies
It includes `<linux/usb/ehci_def.h>` for EHCI mode constants, including USB mode host controller definitions used by core logic. It also relies on the kernel `BIT` macro being available through included kernel headers.

## Integration Points
`core.c` uses these masks for reset, PHY mode configuration, low-power mode, burst settings, and IRQ dispatch. `otg.c` and `otg_fsm.c` use OTGSC bits. `host.c` uses PORTSC and host-related bits when wrapping EHCI behavior.

## Risks
These constants are direct hardware ABI. Wrong masks can write one-to-clear bits accidentally, force the wrong PHY width/mode, or corrupt endpoint enable/stall state. Several macros differ between LPM and non-LPM register layouts, so callers must use the correct OP register chosen by `ci->hw_bank.lpm`.

## Test/Build Signals
Compile signals are broad because most ChipIdea objects include this file. Runtime validation includes correct controller reset, PHY mode selection, OTG ID/VBUS interrupt handling, endpoint operation, and no unexpected port status bit loss.
