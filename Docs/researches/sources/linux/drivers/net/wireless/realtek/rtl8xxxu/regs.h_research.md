# Research: sources/linux/drivers/net/wireless/realtek/rtl8xxxu/regs.h

## Purpose
`regs.h` is the hardware register map for the `rtl8xxxu` USB Realtek wireless driver family. It names MMIO/USB-accessed MAC, system, firmware, interrupt, EFUSE, GPIO, LED, TX/RX, timing, security, and PHY/BB register offsets plus the bit masks used by chip-specific implementation files. The file has no executable logic; its purpose is to keep hardware constants centralized so register programming code can use symbolic names instead of raw offsets.

## Important APIs/Data Structures
The primary "API" is a large set of preprocessor constants. Important groups include system bring-up registers such as `REG_SYS_ISO_CTRL`, `REG_SYS_FUNC`, `REG_APS_FSMCO`, `REG_SYS_CLKR`, and `REG_RF_CTRL`; EFUSE access selectors such as `REG_EFUSE_CTRL`, `REG_EFUSE_TEST`, `EFUSE_WIFI_SELECT`, and BT EFUSE selections; firmware and H2C mailbox registers such as `REG_MCU_FW_DL`, `REG_HMBOX_EXT_*`, and C2H/interrupt registers; LED/GPIO controls such as `REG_LEDCFG*`, `REG_GPIO_*`, and multi-function WLAN/BT/GPS controls; and interrupt masks including `REG_HIMR0` and `IMR0_*`.

The constants use kernel bit helpers (`BIT`, `GENMASK`) and sometimes encode masks, shifts, and enumerated values as adjacent macros, for example `LEDCFG0_LED0CM`, `LED_MODE_SW_CTRL`, and `LED_SW_ON`.

## Control Flow
There is no runtime control flow in this header. Driver control flow consumes these constants during hardware initialization, power transitions, firmware download, EFUSE reads, LED changes, interrupt enable/ack paths, RF path programming, and TX/RX queue setup. The ordering in the file follows device register address ranges, which is the main navigation model.

## Dependencies
The header assumes kernel macro definitions for `BIT()` and `GENMASK()` from the includer context. It also depends on the Realtek register layout remaining stable for the supported USB chips; some comments call out chip-specific aliases, such as `REG_AFE_PLL_CTRL` also being `REG_AFE_CTRL2` on 8723bu/8192eu.

## Integration Points
The integration surface is the rest of the `rtl8xxxu` driver, especially chip files and core USB register accessors that read or write these offsets. Firmware loading code checks bits such as `MCU_FW_DL_ENABLE` and `MCU_FW_DL_READY`; power code uses system clock and APS FSM bits; EFUSE code uses cell selectors and access enables; interrupt paths program `HIMR`/`HISR` style masks.

## Risks
Incorrect offsets or masks can produce hard-to-debug hardware failures: failed firmware boot, stuck RF power state, lost interrupts, bad LED/GPIO behavior, or corrupted EFUSE reads. Several register names are reused across chip generations, so a value that is correct for one device can be wrong for another if chip-specific code does not gate it carefully. The file also relies on maintainers preserving bit width semantics when using masks and shifts.

## Test/Build Signals
A compile test of the `rtl8xxxu` module catches missing macro dependencies and syntax errors. Runtime signals are hardware-oriented: firmware download completes, interrupts arrive and clear, RF turns on/off correctly, EFUSE parsing succeeds, and association/traffic tests pass on each supported chip generation. Because this file is pure definitions, meaningful validation requires exercising code that writes the affected registers.
