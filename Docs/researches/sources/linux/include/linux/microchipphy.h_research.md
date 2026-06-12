# Research: sources/linux/include/linux/microchipphy.h

## Purpose
This header defines register addresses and bit masks for Microchip LAN88xx/LAN78xx PHY support, including interrupt handling, extended-page access, MDIX control, chip ID/revision MMDs, downshift control, and DSP tuning registers.

## Important APIs/Data Structures
There are no functions or structures. Important constants include `LAN88XX_INT_MASK`, `LAN88XX_INT_STS`, individual interrupt mask/status bits, `LAN88XX_EXT_PAGE_ACCESS`, page selectors, `LAN88XX_EXT_MODE_CTRL` MDIX fields, MMD3 chip ID/revision registers, LAN78xx LED/control registers, and Ardennes DSP page/register values.

## Control Flow
The header is data-only. PHY driver code reads or writes the named registers, masks interrupt sources, acknowledges status, switches extended pages, and updates device-specific fields.

## Dependencies
It uses `BIT()` and `GENMASK()` macros supplied by normal kernel include context. It has no explicit includes, keeping the file lightweight but dependent on callers including standard bit definitions.

## Integration Points
The constants are consumed by Microchip PHY drivers and by embedded LAN78xx PHY support. They map driver operations onto hardware register layouts for interrupts, MDIX mode, LED mode, downshift, and DSP configuration.

## Risks
Extended page registers require correct page selection and restoration; using page-specific addresses on the wrong page can alter unrelated hardware state. Interrupt mask and status bits are similarly named but not interchangeable.

## Test/Build Signals
Compilation of Microchip PHY drivers validates macro availability. Runtime signals include correct interrupt enable/status handling, link-change notification, MDIX behavior, chip revision detection, and successful LAN78xx embedded PHY configuration.
