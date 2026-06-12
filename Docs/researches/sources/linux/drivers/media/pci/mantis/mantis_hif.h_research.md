# Research: sources/linux/drivers/media/pci/mantis/mantis_hif.h

## Purpose
`mantis_hif.h` declares the Mantis host-interface API for CAM memory and I/O transactions.

## Important APIs/Data Structures
The header exposes `mantis_hif_read_mem`, `mantis_hif_write_mem`, `mantis_hif_read_iom`, `mantis_hif_write_iom`, `mantis_hif_init`, and `mantis_hif_exit`. All functions operate on `struct mantis_ca`, which owns the CA/HIF coordination state.

## Control Flow
The expected sequence is HIF init during CA setup, repeated memory/I/O reads and writes while a CAM is present, and HIF exit during CA teardown before PCI/MMIO state disappears.

## Dependencies
It depends on the CA structure declaration supplied by local Mantis CA headers and on register-level behavior implemented in `mantis_hif.c`.

## Integration Points
The declarations are consumed by the CA access layer and indirectly by PCMCIA/CAM handling code.

## Risks
The API does not carry explicit locking; callers rely on the CA layer and HIF implementation to serialize hardware access and handle teardown.

## Test/Build Signals
Compile-time signal is linkage against `mantis_hif.c`. Runtime signal is successful CAM memory/I/O access without HIF wait timeout errors.
