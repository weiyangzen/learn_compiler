# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.h

## Purpose
This header declares NFP device IDs and the static device-information structure used by probe and low-level PCIe setup.

## Important APIs/Data Structures
It defines PCI vendor/device IDs for Netronome/Corigine NFP variants, `enum nfp_dev_id`, `struct nfp_dev_info`, and the external `nfp_dev_info` table. `struct nfp_dev_info` separates required fields from PF-only fields.

## Control Flow
There is no runtime flow. Consumers match PCI IDs to `enum nfp_dev_id` values and then use the matching metadata entry.

## Dependencies
The header includes Linux integer types. It relies on consumers including appropriate PCI headers when using the PCI ID constants in device tables.

## Integration Points
It connects PCI device matching, queue-controller setup, DMA configuration, and `nfp_cpp_from_nfp6000_pcie()` through shared ASIC metadata.

## Risks
Device ID mismatches or wrong enum-to-table ordering would silently select wrong hardware parameters. Consumers must respect the comment that PF-only fields are not valid for VF entries.

## Test/Build Signals
Build signals include successful compilation of probe tables and users of `nfp_dev_info`. Runtime signals include expected chip names and correct queue/BAR limits for the attached device.
