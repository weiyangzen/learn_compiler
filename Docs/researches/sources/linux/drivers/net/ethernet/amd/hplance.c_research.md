# Research: sources/linux/drivers/net/ethernet/amd/hplance.c

## Purpose

This file implements the HP300 DIO LANCE Ethernet board glue driver. It delegates common Am7990 LANCE data-path logic to the generic `7990.h` implementation and supplies DIO probing/removal, board reset, MAC-address extraction from NVRAM, register access callbacks with DIO acknowledge polling, board-level interrupt enable/disable, and module registration.

## Important APIs/Data Structures

- `struct hplance_private` embeds the generic `struct lance_private` as its first member for use by generic LANCE helpers.
- `hplance_dio_tbl` matches DIO LAN devices, and `hplance_driver` registers probe/remove callbacks with the DIO bus.
- `hplance_netdev_ops` maps open/close to local board-control wrappers and TX/multicast/netpoll to generic LANCE functions.
- `hplance_writerap()`, `hplance_writerdp()`, and `hplance_readrdp()` implement generic LANCE register callbacks with HP DIO `LE_ACK` polling.
- `LANCE_LOG_TX_BUFFERS` and `LANCE_LOG_RX_BUFFERS` configure the generic LANCE ring sizes for the 16 KB HP board RAM budget.

## Control Flow

- Module initialization registers the DIO driver.
- `hplance_init_one()` allocates an Ethernet device, reserves the DIO memory region, calls `hplance_init()` to fill netdev and generic LANCE state, registers the netdev, stores DIO driver data, and prints select code, MAC, and IRQ.
- `hplance_init()` resets the board, reads the Ethernet address from NVRAM as one nibble per byte, sets `dev->base_addr`, netdev ops, and DMA value, then fills generic `lance_private` fields: base address, init-block location, CSR3 busmaster byte-swap value, DIO IPL, register callbacks, and ring constants.
- `hplance_open()` calls generic `lance_open()` and then enables board-level interrupts through `HPLANCE_STATUS`.
- `hplance_close()` disables board-level interrupts before calling generic `lance_close()`.
- Removal unregisters the netdev, releases the DIO memory resource, and frees the device.

## Dependencies

- Linux DIO bus, netdevice, etherdevice, skbuff, interrupt, delay, IO, and module APIs.
- `hplance.h` for HP board offsets and status bits.
- `7990.h` for the generic LANCE implementation and `struct lance_private`, register offsets, ring constants, and data-path helpers.
- HP300 DIO platform address conventions via `DIO_VIRADDRBASE`.

## Integration Points

- DIO bus matching uses `DIO_ID_LAN`.
- Generic LANCE code calls the writer/read callbacks stored in `lp->lance`.
- The network stack enters through `hplance_netdev_ops`, but most packet handling is generic LANCE behavior.
- Board-level interrupts are controlled separately from LANCE CSR interrupt enable.

## Risks

- Register access loops wait for `LE_ACK` without a timeout; broken hardware could spin forever.
- The driver assumes NVRAM nibble layout and DIO offsets exactly match HP300 hardware.
- `lance_init_block` is placed at a fixed board RAM offset and `lance_init_block` LANCE address is set to NULL, relying on generic code semantics for same-RAM addressing.
- Correct behavior depends on the embedded generic `struct lance_private` being layout-compatible with `netdev_priv(dev)` casts in both local and generic code.

## Test/Build Signals

- Build signal: HP300/DIO configurations must provide DIO and generic 7990 definitions.
- Probe signal: successful registration prints device name, select code, MAC address, and DIO IPL.
- Runtime signal: generic LANCE open/TX/RX/multicast behavior plus board-level `LE_IE` interrupt enable confirm integration.
- Failure signal: inability to reserve the DIO memory resource returns `-EBUSY`; generic `lance_open()` failures abort open before interrupts are enabled.
