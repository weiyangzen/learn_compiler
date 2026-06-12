# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.h

## Purpose
Declares the VF-side PF/VF protocol transport functions.

## Important APIs/Data Structures
Transport send/request/block-message functions and comms enablement entry points.

## Control Flow
Header only.

## Dependencies
Uses forward declarations only.

## Integration Points
Included by VF control-message logic and VF device setup.

## Risks
Low; declaration drift is the main concern.

## Test/Build Signals
Successful linkage with VF-side messaging code.
