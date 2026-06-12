# Research: sources/linux/include/linux/fsl/ntmp.h

## Purpose
`ntmp.h` declares NXP NETC table management protocol data structures and helper APIs for control BD rings, MAC filter table entries, and RSS table entries.

## Important APIs/Data Structures
`struct maft_keye_data` stores MAC key data; `struct maft_cfge_data` stores SI bitmap config; `struct maft_entry_data` combines them. `struct netc_cbdr_regs` maps control ring registers. `struct netc_swcbd` represents software command buffers. `struct netc_cbdr` stores ring device, register set, indexes, DMA memory, SW descriptors, and a mutex. `struct ntmp_user` binds rings, device, and table versions. APIs initialize/free CBDRs and add/query/delete MAFT entries or update/query RSST entries, with no-op stubs when `CONFIG_NXP_NETC_LIB` is disabled.

## Control Flow
Users initialize a control BD ring, serialize command descriptors through `ring_lock`, issue table operations, then free ring resources.

## Dependencies
It includes bitops and Ethernet address headers, and uses device, DMA, mutex, and endian types.

## Integration Points
NETC switch/NIC drivers use these APIs to manage hardware tables through a shared library.

## Risks
Disabled-config stubs return success, so callers must understand whether table changes actually occur. Ring indexes and DMA alignment must remain consistent.

## Test/Build Signals
Build with and without `CONFIG_NXP_NETC_LIB`, initialize/free rings, add/query/delete MAC entries, update/query RSS tables, and test concurrent command serialization.
