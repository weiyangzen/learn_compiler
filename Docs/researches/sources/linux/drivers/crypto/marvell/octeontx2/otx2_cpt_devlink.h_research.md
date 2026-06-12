# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.h

## Purpose
Defines the small devlink wrapper state and exported registration APIs for the OcteonTX2/CN10K CPT PF devlink integration.

## Important APIs/Data Structures
- `struct otx2_cpt_devlink` stores the `struct devlink *` handle and owning `struct otx2_cptpf_dev *`.
- Declares `otx2_cpt_register_dl()` and `otx2_cpt_unregister_dl()`.

## Control Flow
- This header is declarative.
- `otx2_cpt_devlink.c` allocates and fills the wrapper during PF bring-up and tears it down on PF removal.

## Dependencies
- Includes shared common definitions and the PF device header.
- Depends on the kernel devlink type indirectly through included headers.

## Integration Points
- Serves as the PF-private state bridge between the CPT PF driver and the devlink subsystem.

## Risks
- The wrapper is intentionally thin, so any future expansion of devlink state must stay synchronized with `devlink_priv()` allocation sizing.

## Test/Build Signals
- Build signal: PF devlink code compiles against this shared wrapper definition.
- Runtime signals are successful registration and teardown of the PF devlink instance without leaks or stale backpointers.
