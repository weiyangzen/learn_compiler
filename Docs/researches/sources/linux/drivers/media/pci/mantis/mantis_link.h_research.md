# Research: sources/linux/drivers/media/pci/mantis/mantis_link.h

## Purpose
`mantis_link.h` defines constants for the Mantis host-interface/link status bits used around CAM, GPIO, and GPIF event handling.

## Important APIs/Data Structures
The header provides bit definitions such as CAM presence/status flags and HIF/GPIF event masks consumed by CA, HIF, event, and common code. It does not define functions.

## Control Flow
The constants are interpreted when IRQ0/GPIF status is latched, when HIF waits for operation completion, and when event work decides whether CAM insertion/removal or access events occurred.

## Dependencies
It is a local hardware contract header and depends primarily on Mantis register semantics; it is included by `mantis_common.h` and then flows into most Mantis source files.

## Integration Points
The definitions bridge low-level register state to `mantis_hif.c`, `mantis_evm.c`, and CA-facing code.

## Risks
Incorrect bit definitions would produce subtle CAM detection or HIF access failures. Because the header is included widely, name collisions or semantic changes have broad blast radius.

## Test/Build Signals
Build signal is successful inclusion through `mantis_common.h`. Runtime signals are correct CAM status transitions and no spurious GPIF/HIF errors during CI access.
