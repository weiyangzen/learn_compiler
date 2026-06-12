# Research: sources/linux/drivers/net/ethernet/8390/xsurf100.c

## Purpose

`xsurf100.c` is a Zorro bus wrapper for Individual Computers X-Surf 100 boards. It does not implement a complete netdev by itself; instead it reserves and maps X-Surf 100 control/data regions, builds AX88796 platform data with board-specific fast transfer callbacks and IRQ filtering, and registers a child `ax88796` platform device.

## Important APIs and Data Structures

- `struct xsurf100_ax_plat_data` embeds `struct ax_plat_data` and adds mapped control registers plus the 32-bit data access area.
- `is_xsurf100_network_irq()` filters shared Amiga port interrupts by reading X-Surf 100 IRQ status bits.
- `z_memcpy_fromio32()` and `z_memcpy_toio32()` force 32-bit Zorro data cycles for the FPGA data area.
- `xs100_read()` and `xs100_write()` combine block 32-bit transfers with 16-bit/8-bit dataport tails.
- `xs100_block_input()` and `xs100_block_output()` are AX88796-compatible remote-DMA callbacks installed into platform data.
- `xsurf100_driver` is the Zorro driver matching the X-Surf 100 product ID.

## Control Flow

`xsurf100_probe()` reserves the X-Surf 100 control registers and 32-bit data area, initializes a static AX88796 register-offset table, fills `xsurf100_ax_plat_data` with AX88796 EEPROM/word-mode/DCR/RCR settings, maps the control and data regions, assigns the X-Surf block transfer callbacks and IRQ filter, and registers a child platform device named `ax88796` with IRQ and register-memory resources. The child AX88796 driver then owns netdev allocation, PHY setup, 8390 initialization, and network operations.

The block callbacks program the 8390 remote-DMA registers through AX88796 register offsets and transfer data through the X-Surf 100 fast data area. TX waits for `ENISR_RDC`; on timeout it calls the AX reset callback and exported `ax_NS8390_reinit()`. Remove unregisters the child platform device, unmaps the control/data areas, and releases both memory regions.

## Dependencies

The file depends on Zorro bus APIs, platform-device APIs, Amiga interrupt definitions, `<net/ax88796.h>`, 8390 register definitions from `8390.h`, and Zorro I/O helpers (`z_readb`, `z_writeb`, `z_readw`, `z_writew`, `z_readl`, `z_writel`). It also depends on the AX88796 platform driver being available to bind the generated child device.

## Integration Points

- Zorro matching is exposed through `MODULE_DEVICE_TABLE(zorro, xsurf100_zorro_tbl)`.
- A child platform device named `ax88796` is registered with resources and platform data.
- AX88796 uses `xs100_block_input()`, `xs100_block_output()`, and `is_xsurf100_network_irq()` through platform data.
- `ax_NS8390_reinit()` is called for recovery after X-Surf transmit DMA timeout.

## Risks

- The local platform-data struct is copied into the child platform device, but it contains mapped pointer values; lifetime is handled by explicit unmap on remove and depends on platform-device teardown ordering.
- Fast transfer routines assume 32-bit-aligned/count behavior for the block portion and then manually handle tails.
- The static register-offset table is shared across devices, which is fine for one layout but would be fragile if per-device variation were added.
- IRQ filtering depends on the `0xaaaa` status mask and shared Amiga ports IRQ semantics.
- The inspected source contains a duplicated `ei_outb(E8390_RWRITE...)` in TX setup, a maintenance warning.

## Test and Build Signals

Build coverage requires Zorro, Amiga, AX88796 platform data, and the AX88796 child driver. Probe should reserve both memory regions, map control/data areas, register the child platform device, and allow the AX88796 probe to complete. Runtime tests should cover shared IRQ filtering, RX/TX through fast 32-bit data area plus tail paths, Tx RDC timeout recovery through AX reinit, and remove cleanup ordering for child device unregister, iounmap, and region release.
