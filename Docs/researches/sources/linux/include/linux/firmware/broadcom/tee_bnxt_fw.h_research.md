# Research: sources/linux/include/linux/firmware/broadcom/tee_bnxt_fw.h

## Purpose
This header declares Broadcom BNXT firmware helpers backed by a Trusted Execution Environment.

## Important APIs/Data Structures
The APIs are `tee_bnxt_fw_load()` for loading firmware into a PCI device and `tee_bnxt_copy_coredump()` for copying a TEE-mediated core dump from a shared buffer.

## Control Flow
The BNXT driver calls into these helpers during firmware load or coredump collection, passing a `struct pci_dev`, firmware name, buffer addresses, and sizes.

## Dependencies
It includes `linux/types.h`; the signatures also depend on PCI device declarations supplied by including code.

## Integration Points
BNXT Ethernet driver firmware management and TEE-secured firmware services integrate through this boundary.

## Risks
Buffer size and DMA/shared-memory assumptions are critical. Firmware load failures must propagate clearly so the network device does not continue with inconsistent firmware state.

## Test/Build Signals
Build signals are BNXT driver configurations with this TEE interface. Runtime signals include firmware load success/failure and coredump collection on supported Broadcom devices.
