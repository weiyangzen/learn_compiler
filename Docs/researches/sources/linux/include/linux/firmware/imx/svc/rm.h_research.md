# Research: sources/linux/include/linux/firmware/imx/svc/rm.h

## Purpose
This header defines i.MX SCU resource-management service function identifiers and ownership query helpers.

## Important APIs/Data Structures
`enum imx_sc_rm_func` enumerates partition, resource, pad, memory-region, master, peripheral, MSI, and ownership operations. APIs include `imx_sc_rm_is_resource_owned()` and `imx_sc_rm_get_resource_owner()`.

## Control Flow
Resource-management callers use SCU RPCs to query or manipulate partition/resource ownership and access policy. The declared helpers provide common ownership checks.

## Dependencies
It includes `linux/firmware/imx/sci.h`.

## Integration Points
i.MX drivers that must verify resource ownership before probing or configuring hardware use these RM service calls.

## Risks
Incorrect ownership assumptions can make Linux touch resources assigned to another partition or fail to claim resources it should manage.

## Test/Build Signals
Build signals are i.MX SCU RM clients. Runtime signals include ownership query success, partition-aware driver probing, and resource access denial handling.
