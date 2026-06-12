# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.h

## Purpose

`otx2_devlink.h` declares the minimal devlink private state and lifecycle functions used by the RVU NIC driver. It separates devlink registration details from the common NIC header and PF lifecycle code.

## Important APIs and Data Structures

`struct otx2_devlink` stores the devlink handle and the owning `struct otx2_nic *pfvf`. The handle is used for registration/unregistration, and the NIC pointer is used by devlink callbacks to reach flow configuration and eswitch state.

The declared APIs are `otx2_register_dl(struct otx2_nic *pfvf)` and `otx2_unregister_dl(struct otx2_nic *pfvf)`.

## Control Flow

`otx2_pf.c` calls the registration API during probe after the netdev and offload subsystems are initialized. Callback code in `otx2_devlink.c` obtains the private object through `devlink_priv`, then follows `otx2_dl->pfvf` back to the NIC state. Remove and probe-error paths call unregister to release the devlink instance and parameter registrations.

## Dependencies

The header forward-uses `struct devlink` and `struct otx2_nic`; those complete definitions are provided through the include graph rooted in `otx2_common.h`. The implementation depends on Linux devlink APIs.

## Integration Points

`otx2_common.h` includes this header and embeds `struct otx2_devlink *dl` inside `struct otx2_nic`. `otx2_devlink.c` implements the declared functions and fills the struct. `otx2_pf.c` owns lifecycle ordering.

## Risks

The structure is intentionally small, so most risk is lifecycle-related. Callers must not call unregister unless registration succeeded and `pfvf->dl` is valid. Devlink callbacks assume the NIC object outlives the devlink instance.

## Test and Build Signals

Successful build verifies that forward declarations and include ordering are sufficient. Runtime signals are successful devlink allocation during probe, valid `devlink_priv` dereferences in parameter callbacks, and clean devlink unregister/free during remove.
