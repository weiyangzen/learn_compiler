# Research: sources/linux/drivers/net/wireless/ti/wl18xx/reg.h

## Purpose
Defines wl18xx memory map bases, partition constants, register addresses, boot/mailbox/status addresses, chip IDs, interrupt trigger bits, PLL/clock constants, fuse masks, and hardware revision enumerations.

## Important APIs and Data Structures
- Address bases cover code, data, double-buffer, key search, PHY, top OCP, packet RAM, host, SDIO/WSPI, config, interrupt, UART, FIFO, and PMAC regions.
- Boot and runtime registers include ECPU control, interrupt no-clear/ack/trigger/mask, chip ID, scratch pads, command/event mailbox pointers, EEPROM-less indicator, WELP command, enable register, fuse registers, command mailbox address, and firmware status address.
- PLL and clock constants define register addresses, masks, and values used by `wl18xx_set_clk`.
- Chip IDs identify WL185x PG10/PG20, and fuse masks decode PG/ROM/metal/RDL/package information.
- `enum wl18xx_rdl_num` maps RDL/package variants for logging.

## Control Flow
No executable flow exists. Boot and setup code reads/writes these addresses through wlcore IO and wl18xx top-register helpers, with partition tables determining address translation.

## Dependencies
- Uses kernel `BIT` macro and wlcore register/partition abstractions via including C files.
- Constants are consumed primarily by `main.c`, `io.c`, and boot-time chip identification.

## Integration Points
This header is the hardware register ABI for wl18xx. It ties partition definitions in `main.c` to physical firmware/hardware regions and supports boot, PLL setup, interrupt control, mailbox discovery, fuse decoding, and PLT mode indication.

## Risks
- Incorrect addresses or masks can prevent boot, corrupt firmware memory, mis-detect hardware revision, or mis-handle interrupts.
- Some constants are used only under specific chip revisions; comments note workarounds that should not be casually removed.
- Register trigger bit definitions must align with wlcore interrupt acknowledgement and command trigger semantics.

## Test/Build Signals
- Build only checks syntax and referenced constant names.
- Runtime validation includes successful chip ID reads, PLL setup, firmware boot, mailbox pointer reads, interrupt handling, fuse version logs, and MAC address extraction.
