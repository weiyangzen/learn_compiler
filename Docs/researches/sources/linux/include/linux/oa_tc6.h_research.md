# Research: sources/linux/include/linux/oa_tc6.h

## Purpose
Declares the OPEN Alliance TC6 10BASE-T1x MAC-PHY SPI framework interface used by Ethernet MAC drivers that talk to a TC6 MAC-PHY over SPI.

## Important APIs/data structures
`struct oa_tc6` is opaque. APIs cover lifecycle (`oa_tc6_init`, `oa_tc6_exit`), register access (`oa_tc6_read_register(s)`, `oa_tc6_write_register(s)`), transmit handoff (`oa_tc6_start_xmit`), and zero-align receive-frame enablement.

## Control flow
A driver creates a TC6 context from a `spi_device` and `net_device`, configures the MAC-PHY through register reads/writes, passes SKBs to `oa_tc6_start_xmit`, optionally enables zero-aligned receive frames, and releases the context on remove.

## Dependencies
Depends on `<linux/etherdevice.h>` for networking types and `<linux/spi/spi.h>` for SPI device integration.

## Integration points
Integrates SPI transport, netdev TX paths, and 10BASE-T1x MAC-PHY register protocol handling behind an opaque helper object.

## Risks
Register addresses, burst lengths, and SPI framing must match the TC6 protocol; network driver lifetime must keep the netdev and SPI device valid while the opaque context is active.

## Test/build signals
Build signals are prototype compatibility with MAC-PHY drivers. Runtime signals include successful TC6 init, register read/write return codes, TX completion behavior, and valid receive-frame alignment.
