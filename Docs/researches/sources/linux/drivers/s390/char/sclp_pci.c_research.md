# Research: sources/linux/drivers/s390/char/sclp_pci.c

## Purpose
Provides SCLP PCI I/O adapter configure/deconfigure and PCI error-report notification support.

## Important APIs/Data Structures
Defines PCI command words and adapter type `SCLP_ATYPE_PCI`. `struct pci_cfg_sccb` carries adapter type and FID. `sclp_pci_event` owns `EVTYP_ERRNOTIFY` sends during reports. Public APIs include `sclp_pci_configure()`, `sclp_pci_deconfigure()`, and `sclp_pci_report()`.

## Control Flow
Configure/deconfigure check `SCLP_HAS_PCI_RECONFIG`, allocate a page SCCB, submit the command, and accept response `0x0020` or `0x0120`. Reports validate version, action, and length, serialize through `sclp_pci_mutex`, temporarily register the error-notify sender, build an event buffer with FH/FID and report data, queue it, wait for completion, validate response `0x0020`, and unregister.

## Dependencies
Depends on SCLP core, zPCI report structures, completions, mutexes, DMA page allocation, and SCLP facility detection.

## Integration Points
Used by zPCI error handling and adapter configuration code to communicate with firmware.

## Risks
Report registration is temporary and serialized to avoid event-mask collisions. Oversized report payloads are rejected. Unsupported actions or versions return `-EINVAL`.

## Test/Build Signals
Runtime signals include adapter state changes, `-EOPNOTSUPP` without facility bits, accepted error-notify sends, and warning logs on failed response/status.
