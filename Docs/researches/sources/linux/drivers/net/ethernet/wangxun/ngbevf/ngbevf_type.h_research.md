# Research: sources/linux/drivers/net/ethernet/wangxun/ngbevf/ngbevf_type.h

## Purpose
`ngbevf_type.h` defines PCI device IDs and static limits/defaults for the ngbe virtual-function driver.

## important APIs/data structures
Definitions include `NGBEVF_DEV_ID_*` VF PCI IDs, one MSI-X vector, one Rx queue, one Tx queue, default Tx/Rx descriptor counts of 128, and default Tx/Rx work limits of 256. There are no structs or functions.

## control flow
The header drives probe matching through PCI IDs and constrains queue setup in `ngbevf_main.c`. It also sets default ring sizes and NAPI work limits during software initialization.

## Dependencies
This header is self-contained apart from basic macro support already available to the including C file.

## integration points
`ngbevf_main.c` uses all values here for PCI matching, netdevice allocation sizing, MSI-X limits, queue limits, and ring/work defaults.

## Risks
The one-queue/one-vector limits must remain consistent with the PF’s VF queue provisioning and shared VF code. Adding hardware variants requires adding IDs here and in the PCI table.

## test/build signals
Build signal is successful inclusion by `ngbevf_main.c`. Runtime validation includes binding to each listed VF PCI ID and allocating/registering exactly the supported queue/vector counts.
