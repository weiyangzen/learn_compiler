# Research: sources/linux/drivers/net/can/m_can/m_can_platform.c

## Purpose
`m_can_platform.c` is the platform-device glue for I/O-mapped Bosch M_CAN controllers. It maps separate controller and Message RAM resources, obtains clocks and an optional PHY transceiver, wires MMIO callbacks into the common class, and handles runtime/system power management.

## Important APIs/data structures
`struct m_can_plat_priv` embeds `struct m_can_classdev` and stores `base` for M_CAN registers plus `mram_base` for Message RAM. `m_can_plat_ops` uses `readl`/`writel` for registers and `ioread32`/`iowrite32` loops for FIFO/RAM access. The OF match table recognizes `bosch,m_can`.

## Control flow
Probe allocates the class device, obtains `hclk` and `cclk`, maps the named `m_can` resource, optionally reads the `int0` IRQ, maps the `message_ram` resource, obtains an optional PHY, sets bitrate limits from the PHY when present, fills class fields, enables runtime PM, and registers the M_CAN class. Open/close behavior is handled by `m_can.c`. Removal unregisters the class, disables runtime PM, and frees the netdevice. Runtime suspend disables clocks; runtime resume enables `hclk` then `cclk`. System suspend/resume calls common M_CAN helpers.

## Dependencies
This file depends on platform device resources, device properties, clocks, optional PHY, I/O memory, PM runtime, and `m_can.h`. Device tree must provide `bosch,mram-cfg`, named memory resources, and clock inputs expected by the common class.

## Integration points
It integrates with the common M_CAN class through `m_can_ops`, with devicetree via resource names and compatible string, and with CAN transceiver constraints through `devm_phy_optional_get()`. Runtime PM participates in the class clock-start/stop path.

## Risks
Missing or misnamed `message_ram` or `m_can` resources prevent probe. Optional IRQ handling permits polling mode, but incorrectly described interrupts can lead to a zero IRQ and timer polling instead of real interrupts. Clock enable order must be symmetric with suspend. Shared Message RAM makes correct `bosch,mram-cfg` especially important.

## Test/build signals
Build requires `HAS_IOMEM` and `CAN_M_CAN`. Runtime validation includes successful probe from an OF node, `m_can_class_register()` registering a netdevice, working IRQ or polling mode, correct clock rates for bittiming, runtime suspend/resume without register access failures, and optional PHY max bitrate limiting.
