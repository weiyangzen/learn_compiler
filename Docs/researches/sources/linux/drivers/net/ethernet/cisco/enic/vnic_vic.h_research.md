# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_vic.h

## Purpose
This header defines Cisco VIC provisioning-info constants, TLV type enums, packed wire structures, helper macro, and provisioning helper prototypes.

## Important APIs/Data Structures
- `VIC_PROVINFO_CISCO_OUI` and `VIC_PROVINFO_GENERIC_TYPE` identify the provider/type.
- `enum vic_generic_prov_tlv_type` and `enum vic_generic_prov_os_type` define generic TLV IDs and OS values.
- `struct vic_provinfo` is a packed network-byte-order header with flexible TLV array.
- `VIC_PROVINFO_ADD_TLV()` wraps append-and-goto-error flow used by callers.

## Control Flow
The macro expects an `err` variable and `add_tlv_failure` label in the caller, enforcing a common append failure path. The header otherwise defines serialization layout only.

## Dependencies
Uses kernel integer types and byte-order conventions; implementation is in `vnic_vic.c`.

## Integration Points
Used by ENIC/VIC provisioning code before passing buffers to vNIC firmware init/provision commands.

## Risks
Packed network-order structs are firmware ABI. The macro's implicit variable/label requirements can surprise maintainers and complicate refactors.

## Test/Build Signals
Compile-time macro/prototype use validates most issues. Runtime provisioning success validates serialized TLVs.
