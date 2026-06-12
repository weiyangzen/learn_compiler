# Research: sources/linux/arch/arm64/kernel/hyp-stub.S

## Purpose
Provides the minimal EL2 hypervisor stub used before full KVM/hyp code takes over, including HVC command dispatch, vector installation, optional VHE finalization, and soft-restart support.

## Important APIs/Data Structures
Important labels are `__hyp_stub_vectors`, `elx_sync`, `__finalise_el2`, `enter_vhe`, `__hyp_set_vectors`, `__hyp_reset_vectors`, `finalise_el2`, and `__hyp_get_vectors`. HVC operations include `HVC_SET_VECTORS`, `HVC_FINALISE_EL2`, `HVC_GET_ICH_VTR_EL2`, `HVC_SOFT_RESTART`, and `HVC_RESET_VECTORS`.

## Control Flow
Exceptions at EL2 route through `__hyp_stub_vectors`; synchronous entries land in `elx_sync`, which decodes the HVC function ID and either updates `VBAR_EL2`, finalizes EL2/VHE, returns `ICH_VTR_EL2`, performs a soft restart branch, or reports a stub error. `__finalise_el2` checks that EL2 MMU is off, validates VHE capability and feature overrides, then copies EL1 state into EL2 and rewrites the eventual exception return so execution resumes in EL2h. `enter_vhe` runs in the idmap, flushes TLBs, enables the EL2 stage-1 MMU, disables the EL1 view, and erets back with VHE active.

## Dependencies
Depends on assembler macros for EL2 setup, KVM constants, feature-override structures exported from image vars, and the early boot code that installed the stub vectors. It assumes certain register layouts and EL1/EL2 system register aliases exist.

## Integration Points
Used by early boot, hibernation resume, soft restart, and KVM setup paths that need a temporary EL2 resident vector table before the full hypervisor is installed. The boot path in `head.S` explicitly points `VBAR_EL2` at this stub.

## Risks
EL transitions are inherently fragile. The VHE path assumes the MMU is off and that execution is running in the idmap before enabling EL2 translations. Feature-override misuse can intentionally force stub failure, and any mismatch between copied EL1 state and EL2 execution context can break boot, resume, or KVM startup.

## Test/Build Signals
There is no rich logging; status is mostly the HVC return value (`0` or `HVC_STUB_ERR`). Build/integration signals are the `.hyp.text` and `.idmap.text` sections and explicit callers like `finalise_el2()` and `__hyp_set_vectors()`.
