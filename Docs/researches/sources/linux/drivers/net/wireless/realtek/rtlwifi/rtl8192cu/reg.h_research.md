# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/reg.h

## Purpose
This header reuses the RTL8192CE register map for the RTL8192CU USB driver. It is a shim that lets CU source files include a local `reg.h` while sharing the CE register definitions.

## Important APIs/Data Structures
There are no local APIs or structures. The only meaningful statement is `#include "../rtl8192ce/reg.h"`, which brings in register offsets, masks, and bit definitions used by the CU implementation.

## Control Flow
There is no runtime control flow. The preprocessor expands the shared CE register definitions into CU compilation units.

## Dependencies
The file depends entirely on the presence and compatibility of `../rtl8192ce/reg.h`. All CU files that include this header transitively depend on that shared register map.

## Integration Points
`dm.c`, `hw.c`, `led.c`, `mac.c`, `phy.c`, `rf.c`, `sw.c`, and `trx.c` include this header for register names used in direct hardware reads/writes.

## Risks
CU and CE hardware are similar but not identical; any register definition that differs for USB must be handled outside this shim. Hidden dependence on the CE map can obscure USB-specific differences.

## Test/Build Signals
Compile coverage across all RTL8192CU objects validates include availability. Runtime register access during init, TX/RX, LED, RF, and power operations validates that the shared offsets are suitable for CU hardware.
