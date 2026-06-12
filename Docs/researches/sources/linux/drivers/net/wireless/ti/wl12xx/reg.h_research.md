# Research: sources/linux/drivers/net/wireless/ti/wl12xx/reg.h

## Purpose
`reg.h` defines wl12xx hardware register addresses, boot/control constants, interrupt trigger bits, EEPROM/fuse locations, PLL/clock/top-register constants, chip ID helpers, and rate identifiers for the wlcore-integrated wl12xx layer.

## Important APIs/Data Structures
Key definitions include `REGISTERS_BASE`, `DRPW_BASE`, firmware status address, interrupt registers, scratch pads, OCP access registers/status bits, clock/reference constants, `WL12XX_CMD_MBOX_ADDRESS`, `WL12XX_EEPROMLESS_IND`, `FW_HDR_SIZE`, rate enum values, `WL12XX_INTR_TRIG_CMD`, `WL12XX_INTR_TRIG_EVENT_ACK`, `HI_CFG_DEF_VAL`, PG-version macros, and fuse BD_ADDR registers.

## Control Flow
The header has no executable flow. Its values are consumed by boot, register translation, top-register access, interrupt triggering, firmware mailbox setup, and fuse MAC retrieval.

## Dependencies
It relies on Linux bit macros through consumers. It is paired with `main.c` register table `wl12xx_rtable`, which maps wlcore abstract register IDs to these hardware addresses.

## Integration Points
`main.c` uses this header throughout boot and setup. `event.c` and `cmd.c` depend indirectly on event/command register behavior configured here. wlcore IO uses the register table populated from these constants.

## Risks
Incorrect register values can brick boot sequencing or make interrupts/mailboxes unusable. Many constants differ subtly from wl1251, so cross-generation reuse is unsafe. Clock/PLL constants are especially sensitive to board reference-clock configuration.

## Test/Build Signals
Build checks macro availability. Runtime validation includes successful soft reset, OCP top-register reads/writes, firmware upload/run, event ACK/command trigger operation, and correct fuse MAC/PG-version reads.
