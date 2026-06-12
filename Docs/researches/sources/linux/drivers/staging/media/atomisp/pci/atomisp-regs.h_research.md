# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp-regs.h

## Purpose
This header defines atomisp PCI, Merrifield, CSI, interrupt, power, frequency, and CSI2 receiver register offsets and bit fields. It is a hardware constants file for PCI/IUNIT setup rather than an executable driver.

## Important APIs and Data Structures
There are no functions or structures. Important macro groups include common PCI/MSI register offsets, Merrifield CSI and PCI CSI registers, CSI backend selection bits, interrupt clear/status/enable offsets, ISP power-state fields, CSI lane configuration masks and shifts, ISP frequency request/status fields, supported ISP and HPLL frequency constants, fuse bits, ISP2401 CSI2 port/lane delay registers, `DMA_BURST_SIZE_REG`, and `ISP_DFS_TRY_TIMES`.

## Control Flow
Code including this header reads or writes hardware registers using these offsets and masks. Typical flows include configuring PCI interrupt/MSI registers, enabling CSI receiver paths, setting lane counts, selecting CSI backend, powering the IUNIT/ISP on or off, requesting ISP frequency changes and checking validity/status bits, programming CSI2 settle/termen delay registers, and clearing or enabling interrupts.

## Dependencies
The macros assume kernel `BIT()` is available from included headers in the translation unit. They depend on the atomisp hardware register map for Merrifield/Cherryview-style platforms and on caller code to perform MMIO or PCI config-space access correctly.

## Integration Points
This constants header is used by atomisp PCI and platform code that controls ISP power, CSI ports, interrupt handling, DFS frequency requests, and receiver tuning. Sensor platform configuration ultimately depends on these lower-level register definitions to make CSI lanes and receiver backends ready for sensor streams.

## Risks
Incorrect offsets or masks can cause direct hardware misconfiguration. Some constants distinguish PCI config-space offsets from MMIO offsets, so using the wrong access method is hazardous. CSI lane bit fields differ between Merrifield and Cherryview macros, and backend-selection comments indicate legacy versus Intel receiver paths. Frequency constants and retry counts can affect power/performance stability.

## Test and Build Signals
Build signals include successful compilation of PCI/control code with all referenced macros resolved. Runtime validation should show correct interrupt enable/clear behavior, successful CSI port lane configuration, expected ISP power transitions, valid frequency request/status handling, correct CSI2 settle/termen programming per port/lane, and stable DMA behavior with the configured burst-size register.
