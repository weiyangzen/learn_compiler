# Research: sources/linux/drivers/net/can/sja1000/kvaser_pci.c

## Purpose
This file implements the Kvaser PCIcan/PCIcanx SJA1000 PCI adapter driver. It maps S5920 configuration, Xilinx board-wide, and SJA1000 channel regions, detects the number of channels, and registers them as SocketCAN devices.

## Important APIs/data structures
- `struct kvaser_pci` is stored in the first SJA1000 netdev allocation and tracks PCI device, master/slave channel links, mapped config and resource bases, channel count, and Xilinx version.
- `number_of_sja1000_chip()` probes up to four channels by checking reset mode.
- `kvaser_pci_enable_irq()` and `kvaser_pci_disable_irq()` control S5920 add-on interrupts.
- `kvaser_pci_add_chan()` creates one SJA1000 netdev per channel and links slave devices to the master.

## Control flow
PCI probe enables the device, requests regions, maps config, Xilinx, and channel BARs, counts channels, then registers each channel. Channel zero initializes board-wide state, reads Xilinx version, puts S5920 in passive mode, and enables interrupts; later channels are stored as slave devices in the master board state. Removal starts from the master netdev, disables card interrupts, unregisters slave channels, unregisters the master, unmaps all BARs, releases regions, and disables the PCI device.

## Dependencies
The file depends on PCI resource APIs, MMIO accessors, SocketCAN, and the common SJA1000 core.

## Integration points
SJA1000 integration uses register callbacks, OCR/CDR/clock setup, shared IRQ flags, and registration helpers. PCI drvdata stores the master netdev and owns all shared mappings.

## Risks
Cleanup ownership is concentrated in the master netdev; incorrect master/slave linking can leak or double-free BAR mappings. Channel detection only checks the reset bit and may be sensitive to board state. Interrupt enablement happens before all channels are registered, so probe failure cleanup must disable interrupts reliably.

## Test/build signals
Build uses `CONFIG_CAN_KVASER_PCI`. Runtime signals include Xilinx version and channel count logs, successful channel registration, shared interrupt service across channels, and clean unmap/release on removal.
