# Research: sources/linux/include/linux/pds/pds_common.h

## Purpose
Provides shared constants, device-type identifiers, and exported core-client helper prototypes for the AMD/Pensando PDS driver family.

## Important APIs/Data Structures
Important definitions include `PDS_CORE_DRV_NAME`, PDS internal address sizing constants, `enum pds_core_driver_type`, and `enum pds_core_vif_types`. String constants such as `PDS_DEV_TYPE_VDPA_STR`, `PDS_DEV_TYPE_LM_STR`, `PDS_VDPA_DEV_NAME`, and `PDS_VFIO_LM_DEV_NAME` standardize auxiliary device names. External APIs include notifier registration, PF lookup from VF PCI device, and client register/unregister helpers.

## Control Flow
The file declares the shared control path: consumers register notifiers with `pdsc_register_notify()`, locate a PF-private structure with `pdsc_get_pf_struct()`, then register or unregister a client to obtain or release a firmware client id.

## Dependencies
It includes `linux/notifier.h`, references `struct notifier_block`, `struct pci_dev`, and the opaque PDS core structure `struct pdsc`.

## Integration Points
All PDS subdrivers should use these identifiers to remain consistent with firmware VIF types and auxiliary-bus naming. The notifier hooks connect feature clients to core reset or lifecycle events.

## Risks
`PDS_CORE_ADDR_MASK` uses `PDS_ADDR_LEN`, while this header defines `PDS_CORE_ADDR_LEN`; if no included header defines `PDS_ADDR_LEN`, this is a compile-time bug. Device-type numeric values are ABI-facing and must not be reordered. Client registration names must match expected device strings for auxiliary-driver binding.

## Test/Build Signals
Basic build coverage catches macro-name drift and missing type declarations. Integration tests should register a client, observe notifier delivery, and unregister without leaking a firmware client id.
