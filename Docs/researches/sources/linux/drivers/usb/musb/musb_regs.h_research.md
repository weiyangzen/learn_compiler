# Research: sources/linux/drivers/usb/musb/musb_regs.h

## Purpose
`musb_regs.h` is the shared register vocabulary for MUSB host, gadget, EP0, virtual hub, DMA, and platform glue code. It defines controller bit masks, standard register offsets, endpoint register offsets, bus-control register offsets, and helper accessors for multipoint hub/device address registers.

## Important APIs/data structures
- Defines global control bits for `MUSB_POWER`, `MUSB_INTRUSB`, `MUSB_DEVCTL`, `MUSB_BABBLE_CTL`, ULPI control, test mode, FIFO sizing, and `CONFIGDATA`.
- Defines CSR0 bits for peripheral and host EP0, including WZC masks that protect write-zero-clear fields.
- Defines TXCSR/RXCSR common, peripheral, host, and WZC masks used in transfer paths.
- Defines register offsets for common USB registers, additional control registers, FIFO sizing, endpoint-local registers, and host multipoint bus-control registers.
- Inline helpers read/write config data and per-endpoint RX/TX function address, hub address, and hub port through platform `busctl_offset` hooks.

## Control flow
This header has minimal direct control flow. `musb_read_configdata()` selects endpoint zero, then reads config data from the EP0-alias offset. The bus-control helpers compute platform-specific offsets and issue byte reads/writes. Runtime behavior depends on callers using the right WZC masks and mode-specific bit meanings.

## Dependencies
The helpers depend on `musb_readb()`, `musb_writeb()`, and `struct musb` with an initialized `mregs` base and `io.busctl_offset`. The file also includes `tusb6010.h` for `TUSB_EP0_CONF`, which is needed by some shared code paths.

## Integration points
Host and gadget transfer code use these definitions for every CSR, FIFO, interrupt, power, and role transition. Platform glue with unusual layouts, such as sunxi, translates these generic offsets to SoC-specific offsets. DMA code uses TXCSR/RXCSR bits to coordinate DMA abort and completion sequences. Virtual hub code uses POWER and TESTMODE bits for root port control.

## Risks
- Many bits have different meanings in host and peripheral modes; using the wrong mask can clear or set unrelated state.
- WZC masks are critical because several status bits clear on zero writes while one writes may be ignored.
- EP0 aliases reuse TX/RX offsets, so code must select endpoint zero before accessing CSR0/COUNT0/TYPE0/NAKLIMIT0.
- Multipoint helpers rely on platform `busctl_offset`; incorrect translation breaks external hub/TT addressing.

## Test/build signals
Build signals are broad because almost all MUSB files include these constants indirectly. Runtime signals include clean enumeration in host and gadget modes, correct stall/error clearing, root hub test mode, high/full/low speed type programming, and traceable register writes matching expected offsets on platform-specific mappings.
