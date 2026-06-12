# Research: sources/linux/drivers/net/wan/ixp4xx_hss.c

## Purpose
`ixp4xx_hss.c` is a platform HDLC driver for Intel IXP4xx HSS ports. It configures NPE firmware packetized HDLC mode, queue-manager RX/TX descriptor queues, line-control GPIOs, HDLC attach/xmit operations, NAPI receive processing, and synchronous serial ioctls.

## Important APIs/data structures
`struct port` holds the platform device state: NPE handle, queue IDs, GPIO descriptors, netdevice, NAPI, RX/TX buffer tables, coherent descriptor table, clock/loopback settings, carrier state, and HDLC config flags. `struct msg` is the NPE command/response format with endian-specific layout. `struct desc` is the HDLC packet descriptor passed through queue-manager queues. Queue constants define per-port RX, TX, RX-free, TX-ready, and TX-done queues.

## Control flow
Probe verifies platform HDLC/HSS features, requests the NPE, parses queue phandles and GPIOs, allocates an HDLC netdevice, installs `hss_hdlc_attach` and `hss_hdlc_xmit`, initializes NAPI, and registers the device. Open calls `hdlc_open()`, loads NPE firmware if needed, requests and initializes queues/descriptors, sets carrier from DCD GPIO, asserts DTR/RTS, populates RX-free and TX-ready queues, enables NAPI/queue interrupts, configures HDLC and HSS parameters, and starts the NPE packet flow. RX queue interrupts schedule NAPI; polling consumes descriptors, maps status to stats, copies/swaps data on little-endian builds, returns buffers to RX-free, and sends frames upward. TX maps data, obtains a ready descriptor, enqueues it to the TX queue, and manages netif queue stop/wake through TX-done interrupts.

## Dependencies
The driver depends on the generic HDLC core, IXP4xx NPE and queue-manager APIs, platform device and OF phandle parsing, syscon feature detection, GPIO descriptors, DMA mapping/pools, NAPI, and netdevice APIs.

## Integration points
It is registered as a platform driver named `ixp4xx_hss`. The HDLC core calls `hss_hdlc_attach()` for protocol encoding/parity negotiation and `hss_hdlc_xmit()` for actual TX. NPE firmware commands configure HSS timing, lookup tables, packet mode, CRC mode, and flow state. DCD GPIO changes drive netif carrier state.

## Risks
Probe allocates both `ndev` and `port->netdev` but configures/registers `ndev`, while remove uses `port->netdev`; this looks like a local consistency risk visible in the source. Queue and DMA teardown must correctly drain descriptors from NPE queues. Little-endian operation uses bounce buffers and `memcpy_swab32()`, adding alignment and copy risk. NPE command failures call `BUG()`, making firmware/queue errors fatal.

## Test/build signals
Signals include platform probe with valid DT phandles/GPIOs, NPE firmware load, successful queue allocation, HDLC protocol attach with NRZ and CRC16/CRC32, NAPI RX packets, TX-done interrupts, DCD IRQ carrier changes, and clean close with drained queues.
