# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.h

## Purpose
Declares the PF-side PF/VF protocol transport hooks.

## Important APIs/Data Structures
`adf_send_pf2vf_msg`, `adf_recv_and_handle_vf2pf_msg`, and `adf_enable_pf2vf_comms`.

## Control Flow
No runtime flow in the header.

## Dependencies
Uses forward declarations of `struct adf_accel_dev` and `struct pfvf_message`.

## Integration Points
Included by SR-IOV and PF message layers.

## Risks
Minimal; declaration mismatch is the main concern.

## Test/Build Signals
Successful linkage with PF protocol users.
