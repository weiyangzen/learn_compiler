# Research: sources/linux/drivers/net/ethernet/intel/igb/e1000_defines.h

## Purpose
This header is the shared constant catalog for the IGB E1000 hardware layer. It defines register bit masks, shifts, timeout constants, descriptor flags, PHY IDs, NVM offsets, flow-control fields, link speed values, wake-management bits, interrupt masks, and feature-specific constants used by the MAC, PHY, NVM, mailbox, PTP, and queue code.

## Important APIs and Data Structures
- It does not declare functions or structs; its API is macro definitions.
- Major groups include wake-up control/status, `CTRL`/`CTRL_EXT`/`STATUS` bits, receive and transmit control bits, SW/FW semaphore masks, interrupt cause/mask bits, NVM commands and offsets, LED encodings, PHY register IDs and bit fields, MDIC/MDICNFG fields, EEE fields, VLAN table fields, and time-sensitive networking/Qav fields.
- Important constants include `SPEED_10`, `SPEED_100`, `SPEED_1000`, `SPEED_2500`, `NVM_SUM`, `NVM_82580_LAN_FUNC_OFFSET()`, `E1000_SWFW_EEP_SM`, PHY IDs such as `I210_I_PHY_ID`, and flow-control masks such as `NVM_WORD0F_PAUSE_MASK`.

## Control Flow
The header has no runtime control flow. It shapes control flow in implementation files by providing branch conditions, mask tests, field extraction shifts, and register programming values.

## Dependencies
The header depends on kernel macro support such as `BIT()` and `FIELD_GET()` at call sites, plus register names from `e1000_regs.h` for many users. It is included by `e1000_hw.h` and then transitively by most shared IGB implementation files.

## Integration Points
Every listed IGB implementation file uses these definitions to read, write, and interpret hardware registers. `e1000_82575.c` uses device/media/link/NVM/EEE constants; `e1000_i210.c` uses flash, iNVM, PLL, and XMDIO constants; `e1000_mac.c` uses flow control, VLAN, LED, PCIe, and semaphore constants; `e1000_mbx.c` combines with mailbox-specific constants from `e1000_mbx.h`.

## Risks
- Duplicate or overlapping definitions can conceal accidental changes; this file contains repeated I210 flash and LED definitions that currently match.
- Hardware constants are not type-safe, so applying a bit to the wrong register compiles but can misprogram the device.
- Values shared across device generations may have generation-specific semantics, requiring call sites to check `mac.type` or PHY ID.

## Test and Build Signals
Build coverage is broad because most IGB sources include this header. Runtime signals are indirect: correct reset, link negotiation, interrupt behavior, NVM access, PHY access, VLAN filtering, EEE operation, and descriptor processing all depend on these constants matching silicon documentation.
