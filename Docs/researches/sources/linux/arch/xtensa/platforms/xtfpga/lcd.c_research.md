# Research: sources/linux/arch/xtensa/platforms/xtfpga/lcd.c

## Purpose
This file is the XTFPGA board LCD driver used during early Xtensa Linux bring-up. It programs a simple character LCD through fixed MMIO addresses and provides minimal routines to write text and shift the display.

## Important APIs/Data Structures
- `lcd_put_byte(u8 *addr, u8 data)` writes one LCD command or data byte, with a compile-time split between 8-bit and 4-bit bus access.
- `lcd_init()` performs the LCD power-on initialization sequence and registers through `arch_initcall`.
- `lcd_disp_at_pos(char *str, unsigned char pos)` positions the cursor and streams a NUL-terminated string.
- `lcd_shiftleft()` and `lcd_shiftright()` emit display-shift commands.
- `LCD_INSTR_ADDR` and `LCD_DATA_ADDR` map the instruction and data registers from `CONFIG_XTFPGA_LCD_BASE_ADDR`.

## Control Flow
Boot-time flow is linear. `lcd_init()` sends the LCD mode sequence, conditionally performs the extra 4-bit handshake, enables the display, clears it, and prints `XTENSA LINUX`. Later callers use `lcd_disp_at_pos()` to set DDRAM position and write characters one by one with fixed microsecond delays.

## Dependencies
The file depends on Linux delay helpers, `WRITE_ONCE`, `IOADDR()`, and platform-local declarations from `platform/hardware.h` and `platform/lcd.h`. The timings are hard-coded around the board's LCD controller behavior.

## Integration Points
The main external integration is [`setup.c`](./setup.c_research.md), which calls `lcd_disp_at_pos("POWEROFF", 0)` during platform power-off. The exported display helpers are effectively part of board support rather than a generic Linux driver subsystem.

## Risks
There is no readiness polling or locking, so correctness depends on fixed delays and serialized use. The `char *` parameter should be treated as read-only, but the signature does not enforce that. Any mismatch between the configured bus width and FPGA wiring will corrupt output.

## Test/Build Signals
`arch_initcall(lcd_init)` shows this is expected to compile into the platform image and run during initcalls. Successful builds require the XTFPGA platform headers and `CONFIG_XTFPGA_LCD_BASE_ADDR`; runtime validation is mostly visual because the only observable signal is text appearing on the LCD.
