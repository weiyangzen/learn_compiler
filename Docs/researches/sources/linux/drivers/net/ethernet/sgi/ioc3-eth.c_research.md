# Research: sources/linux/drivers/net/ethernet/sgi/ioc3-eth.c

## Purpose
This file implements the SGI IOC3 Ethernet platform driver. It manages IOC3 register programming, NVMEM-based MAC address discovery, RX/TX DMA rings, MII PHY access, link monitoring, interrupts, multicast filtering, and ethtool/MII operations.

## Important APIs/Data Structures
`struct ioc3_private` holds MMIO register pointers, DMA ring memory and addresses, SKB arrays, RX/TX producer-consumer indices, cached MAC/hash registers, a spinlock, MII state, and a timer. Key entry points are `ioc3eth_probe()`, `ioc3eth_remove()`, `ioc3_open()`, `ioc3_close()`, `ioc3_start_xmit()`, `ioc3_interrupt()`, `ioc3_timeout()`, and ethtool/MII helpers.

## Control Flow
Probe obtains resources, reads a one-wire PROM through NVMEM for the MAC address, allocates a netdev, maps registers/SSRAM, requests IRQ, allocates coherent RX/TX rings, initializes MII, discovers SSRAM size, registers the netdev, and reports PHY details. Open resets hardware, allocates RX buffers, starts DMA/interrupts, starts the link timer, and starts the queue. IRQ handling acknowledges events, invokes fatal error recovery, RX packet processing, or TX cleanup. TX maps or copies packets into descriptors, rings the producer doorbell, and stops the queue near ring capacity. Close stops timer, queue, hardware, and frees rings.

## Dependencies
The file depends on Linux netdevice, MII, ethtool, NVMEM, DMA, platform-device, CRC, and SGI architecture headers `<asm/sn/ioc3.h>` and `<asm/pci/bridge.h>`. It conditionally handles PCI-Xtalk bridge DMA attributes.

## Integration Points
It integrates with the platform bus using `module_platform_driver(ioc3eth_driver)`. Network stack integration is through `ioc3_netdev_ops`, ethtool ops, and generic MII ioctl support. Hardware integration is direct MMIO access to IOC3 Ethernet registers and coherent DMA ring programming.

## Risks
RX buffers require IOC3 128-byte alignment and ring entries use hardware-specific address attributes. Error recovery resets hardware while holding the driver lock and must reallocate RX buffers successfully. The TX path has special handling for packets crossing a 16 KB boundary, and DMA unmap lengths must match descriptor buffer lengths.

## Test/Build Signals
Build signals include `CONFIG_SGI_IOC3_ETH`, selected CRC/MII helpers, and SGI IOC3 headers. Runtime signals include successful NVMEM MAC read, PHY discovery, IOC3 SSRAM size message, RX/TX stats, timeout reset logging, and fatal interrupt recovery logs.
