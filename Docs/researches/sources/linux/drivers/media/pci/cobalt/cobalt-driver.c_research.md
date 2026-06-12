# Research: sources/linux/drivers/media/pci/cobalt/cobalt-driver.c

## Purpose
Implements the core Cisco Cobalt PCI driver: PCI probe/remove, MSI setup, BAR mapping, stream topology initialization, HDMI receiver/transmitter subdevice creation, interrupt enabling, V4L2 node registration, and flash probing.

## Important APIs/Data Structures
Key functions include `cobalt_probe`, `cobalt_remove`, `cobalt_setup_pci`, `cobalt_set_interrupt`, `cobalt_stream_struct_init`, `cobalt_subdevs_init`, `cobalt_subdevs_hsma_init`, and `cobalt_pcie_status_show`. The PCI ID table matches Cisco Cobalt device ID `0x2732`. The file owns module parameters `debug` and `ignore_err` and a built-in EDID block used for HDMI receivers.

## Control Flow
Probe allocates `struct cobalt`, registers a V4L2 device, creates an IRQ workqueue, sets up PCI and MSI, maps BARs, reads HDL info, registers I2C adapters, initializes stream metadata, creates ADV7604 input subdevices, optionally creates HSMA ADV7842 receiver or ADV7511 transmitter, registers V4L2/ALSA nodes, enables interrupts, primes subdev interrupt service, and probes flash. Remove reverses flash, interrupts, workqueue, nodes, subdevices, I2C, MSI, BARs, PCI regions, V4L2 device, and memory.

## Dependencies
Depends on PCI/MSI APIs, V4L2 device/subdev/event/control APIs, ADV7604/ADV7842/ADV7511 platform data, Cobalt I2C, V4L2, IRQ, flash, ALSA, and Omnitek DMA helpers.

## Integration Points
This file is the root integration point for all Cobalt modules. It binds hardware resources to `struct cobalt`, creates the stream array consumed by V4L2/ALSA/IRQ/DMA code, and connects I2C subdevices to stream nodes.

## Risks
Initialization has many staged resources; missing cleanup at one stage can leak IRQs, adapters, or subdevices. `cobalt_ignore_err` can keep probing after missing I2C/subdevices, so dummy nodes and absent hardware paths must be handled carefully. MSI cleanup uses `pci_free_irq_vectors`, while one error label calls `pci_disable_msi`; consistency should be checked if modernizing.

## Test/Build Signals
Build should resolve all Cobalt helper symbols and ADV subdevice dependencies. Runtime signals include PCI probe logs, BAR mapping, MSI registration, I2C bus logs, ADV subdevice creation, V4L2 nodes, ALSA devices for audio streams, flash MTD registration, and clean remove/unload.
