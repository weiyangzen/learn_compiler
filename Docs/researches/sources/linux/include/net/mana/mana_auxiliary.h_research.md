# Research: sources/linux/include/net/mana/mana_auxiliary.h

## Purpose
This small header defines the auxiliary-device wrapper used by MANA auxiliary bus consumers.

## Important APIs and Data Structures
The single exported structure is `struct mana_adev`, which embeds `struct auxiliary_device` and carries a pointer to the owning `struct gdma_dev`.

## Control Flow
MANA code can allocate or expose an auxiliary device, initialize the embedded auxiliary core object, and let auxiliary drivers recover the associated GDMA device through `mana_adev::mdev`.

## Dependencies
It depends on `linux/auxiliary_bus.h` and on the GDMA device type from the MANA driver family.

## Integration Points
The integration point is the auxiliary bus boundary between the core MANA/GDMA device and companion drivers such as RDMA support.

## Risks
Lifetime coupling is the primary risk: the embedded auxiliary device and `gdma_dev` pointer must remain valid for auxiliary driver probe/remove callbacks.

## Test and Build Signals
Build signals are auxiliary-bus and MANA companion driver compilation. Runtime signals are successful auxiliary device registration, probe access to `mdev`, and clean unregister/remove ordering.
