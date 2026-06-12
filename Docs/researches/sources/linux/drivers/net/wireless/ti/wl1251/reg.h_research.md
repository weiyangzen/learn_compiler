# Research: sources/linux/drivers/net/wireless/ti/wl1251/reg.h

## Purpose
`reg.h` defines wl1251 register addresses, interrupt bits, RX filter/config masks, EEPROM controls, boot constants, rate identifiers, and firmware-trigger constants. It is the central hardware register contract for the legacy driver.

## Important APIs/Data Structures
Important definitions include `REGISTERS_BASE`, `DRPW_BASE`, ELP control values, `CHIP_ID_1251_*`, scratch-pad registers, ACX interrupt register enum `wl12xx_acx_int_reg`, RX configuration/filter masks, EEPROM registers, boot constants, rate enums, and interrupt trigger bits such as `INTR_TRIG_TX_PROC0` and `INTR_TRIG_RX_PROC1`.

## Control Flow
The file has no runtime control flow. It controls behavior indirectly by binding symbolic names to firmware and hardware values consumed by IO, boot, main, TX, RX, and power-save code.

## Dependencies
It depends on Linux bit macros through consumers and overlaps conceptually with newer wl12xx register definitions, but this header is specific to wl1251's legacy address layout.

## Integration Points
`io.c` translates abstract ACX register IDs from this header. `main.c` uses chip IDs, EEPROM registers, and interrupt masks. `rx.c`/`tx.c` use trigger bits, and `ps.c` uses ELP constants.

## Risks
Any incorrect numeric value can cause silent hardware misprogramming. Some symbols are duplicated or closely named with wl12xx definitions, so mixing headers across generations would be risky. RX filter bit combinations are firmware-facing policy, not just local flags.

## Test/Build Signals
Build validates syntax only; meaningful validation is runtime: chip ID reads match supported IDs, firmware boots, interrupts fire/ack correctly, EEPROM reads complete, and RX filter behavior matches mac80211 requests.
