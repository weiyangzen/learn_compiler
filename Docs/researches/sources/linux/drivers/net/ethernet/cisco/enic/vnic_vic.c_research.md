# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_vic.c

## Purpose
This file builds Cisco VIC provisioning information buffers composed of provider headers and TLVs.

## Important APIs/Data Structures
- `vic_provinfo_alloc()` allocates and initializes a `struct vic_provinfo` with OUI, type, and initial length.
- `vic_provinfo_add_tlv()` appends a typed value in network byte order, updates TLV count and total length, and enforces maximum size.
- `vic_provinfo_size()` returns the serialized buffer size.
- `vic_provinfo_free()` releases the allocation.

## Control Flow
Allocation creates a zeroed maximum-size buffer and sets initial metadata. Each TLV append computes the next TLV address from the current network-order length, verifies capacity, writes type/length/value, increments count, and extends length.

## Dependencies
Depends on `vnic_vic.h`, kernel allocation helpers, network byte-order conversion, and `unsafe_memcpy()` for flexible-array payload copy.

## Integration Points
Provisioning buffers produced here can be passed to firmware through vNIC provisioning commands such as `vnic_dev_init_prov2()`.

## Risks
The TLV structure uses flexible arrays inside a flexible array, hence the explicit `unsafe_memcpy()` annotation. Length accounting is network-byte-order sensitive and off-by-one errors would corrupt firmware payloads.

## Test/Build Signals
Build validates flexible-array usage. Runtime provisioning command success and size bounds from `vic_provinfo_add_tlv()` validate behavior.
