# Research: sources/linux/drivers/nfc/Kconfig

## Purpose
This Kconfig file defines the top-level NFC device-driver menu. It gates all entries on the core `NFC` subsystem and exposes selectable drivers for individual NFC controllers, transports, simulators, and vendor subdirectories.

## Important APIs/Data Structures
The visible symbols defined here are `NFC_TRF7970A`, `NFC_MEI_PHY`, `NFC_SIM`, `NFC_PORT100`, and `NFC_VIRTUAL_NCI`. It also sources child Kconfig files for FDP, PN544, PN533, Microread, NFCMRVL, ST21NFCA, ST NCI, NXP NCI, S3FWRN5, and ST95HF.

## Control Flow
There is no runtime control flow. During configuration, selecting or enabling one symbol constrains the build graph by dependencies such as `SPI`, `USB`, `NFC_DIGITAL`, `NFC_HCI`, `NFC_NCI`, `INTEL_MEI`, and `GPIOLIB`. `source` statements then include per-vendor menus.

## Dependencies
This file depends on the kernel Kconfig language and on NFC core symbols defined elsewhere. Each driver symbol expresses transport or NFC-stack dependencies, for example MEI PHY requires `INTEL_MEI && NFC_HCI`, and the virtual NCI device requires `NFC_NCI`.

## Integration Points
The symbols feed `drivers/nfc/Makefile`, which maps enabled config options to objects or subdirectories. Child Kconfig files add transport-specific symbols used by their own Makefiles.

## Risks
A dependency mistake can expose drivers without their required NFC protocol layer or bus framework, causing compile failures. Because this file sources many subdirectories, menu placement changes can alter discoverability and dependency inheritance for all NFC device drivers.

## Test/Build Signals
Configuration tests should verify menu visibility under `CONFIG_NFC`, symbol hiding when bus/protocol dependencies are missing, module names promised in help text, and matching object selection in `drivers/nfc/Makefile`.
