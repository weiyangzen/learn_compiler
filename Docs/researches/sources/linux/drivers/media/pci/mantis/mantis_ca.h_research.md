# Research: sources/linux/drivers/media/pci/mantis/mantis_ca.h

## Purpose
Declares the Mantis conditional-access initialization and cleanup API.

## Important APIs/Data Structures
Exposes `mantis_ca_init(struct mantis_pci *mantis)` and `mantis_ca_exit(struct mantis_pci *mantis)`.

## Control Flow
No executable flow is present. The header marks CA lifecycle boundaries for probe/remove code.

## Dependencies
Requires `struct mantis_pci` declaration from Mantis common headers included by callers.

## Integration Points
Used by Mantis core/card initialization paths that need DVB EN50221 CA support. The implementation is linked into `mantis_core.o`.

## Risks
The API assumes the caller has initialized DVB adapter and HIF prerequisites before init and will call exit before freeing the parent `mantis_pci`.

## Test/Build Signals
Compile and link checks ensure the lifecycle functions are visible. Runtime validation includes CA init during adapter setup and cleanup during module removal.
