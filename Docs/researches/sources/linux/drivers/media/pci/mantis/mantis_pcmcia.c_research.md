# Research: sources/linux/drivers/media/pci/mantis/mantis_pcmcia.c

## Purpose
`mantis_pcmcia.c` supports PCMCIA/CAM-style access paths for the Mantis conditional-access interface.

## Important APIs/Data Structures
The file works with `struct mantis_ca`, `struct mantis_pci`, HIF access helpers, GPIF/HIF status bits, and CAM attribute/I/O address spaces. It provides the PCMCIA-facing glue used by the CA stack rather than a standalone PCI driver.

## Control Flow
The code participates after CA/HIF initialization: CAM access requests are translated into HIF memory or I/O operations, status is checked against Mantis link/register bits, and errors are returned to the caller for CI handling.

## Dependencies
It depends on Mantis common state, CA/HIF headers, PCMCIA/DVB CA conventions, and Mantis register/link definitions.

## Integration Points
It is part of the optional CAM integration path, complementing `mantis_hif.c` for raw bus access and `mantis_evm.c` for CAM event handling.

## Risks
PCMCIA timing and address-space selection are hardware-sensitive. Any mismatch between CAM event state and HIF operation state can surface as CI read/write failures.

## Test/Build Signals
Build confirms CA/HIF dependencies. Runtime validation requires CAM insertion, attribute memory reads, I/O transactions, and DVB CI operation under interrupt load.
