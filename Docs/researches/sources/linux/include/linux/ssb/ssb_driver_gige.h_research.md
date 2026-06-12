# Research: sources/linux/include/linux/ssb/ssb_driver_gige.h

## Purpose
This header defines the SSB Gigabit Ethernet core glue used to expose a Broadcom 47xx GigE SSB core as a PCI-style network device and provide board-specific accessors.

## Important APIs/Data Structures
Important constants describe GigE register windows, shim registers, RGMII flags, DMA quirks, and resource names. The main structure is `ssb_gige`. APIs include `pdev_is_ssb_gige_core()`, `pdev_to_ssb_gige()`, `ssb_gige_is_rgmii()`, `ssb_gige_have_roboswitch()`, `ssb_gige_one_dma_at_once()`, `ssb_gige_must_flush_posted_writes()`, MAC/PHY address helpers, platform init/map-IRQ hooks, and module init/exit helpers.

## Control Flow
The helpers validate that a `pci_dev` maps to an SSB GigE core, recover the backing `ssb_gige`, then answer capability or board-data questions for Ethernet drivers. Platform init and IRQ mapping are provided when the SSB GigE driver is enabled; otherwise stubs return unsupported values.

## Dependencies
It depends on PCI device structures, SSB devices, board/SPROM data, and optional `CONFIG_SSB_DRIVER_GIGE`.

## Integration Points
This file bridges SSB core discovery with PCI-oriented Ethernet driver code, platform PCI BIOS hooks, IRQ routing, MAC/PHY address provisioning, and board switch/RGMII quirks.

## Risks
Risks include treating arbitrary PCI devices as SSB GigE cores, wrong DMA-serialization or posted-write-flush assumptions, bad MAC address propagation, and missing functionality when compiled without the GigE option.

## Test/Build Signals
Signals include builds with and without `CONFIG_SSB_DRIVER_GIGE`, PCI device binding tests, IRQ mapping tests, MAC/PHY address validation from SPROM, DMA quirk coverage, and network traffic tests on Broadcom 47xx hardware.
