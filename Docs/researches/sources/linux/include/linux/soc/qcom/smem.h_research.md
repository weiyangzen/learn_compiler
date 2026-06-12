# Research: sources/linux/include/linux/soc/qcom/smem.h

## Purpose
Exposes Qualcomm SMEM allocation, lookup, address translation, SoC identification, feature-code, and hwspinlock recovery helpers.

## Important APIs/Data Structures
`QCOM_SMEM_HOST_ANY` selects any host. APIs include availability check, item allocation, item lookup, free-space query, virtual-to-physical translation, SoC ID/feature-code reads, and host hwspinlock busting.

## Control Flow
Clients check SMEM availability, allocate or look up an item by host/item ID, use the returned shared memory according to protocol ownership, and optionally query SoC metadata or recover a stuck remote lock.

## Dependencies
Depends on SMEM provider initialization, physical address types, and shared-memory layout negotiated with firmware or remote processors.

## Integration Points
Remoteproc, socinfo, RPM, modem, WLAN, and other Qualcomm subsystems share data through SMEM items.

## Risks
Wrong host/item IDs or sizes can corrupt data used by remote processors. Returned pointers reference shared memory and require protocol-specific synchronization. Busting a hwspinlock is a recovery action.

## Test/Build Signals
Build signals are Qualcomm SMEM clients compiling. Runtime signals include SMEM availability, successful item lookup/allocation, valid SoC metadata, and no shared-memory corruption.
