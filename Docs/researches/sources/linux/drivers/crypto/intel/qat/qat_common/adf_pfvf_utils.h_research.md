# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_utils.h

## Purpose
Declares shared PF/VF utility routines, CSR field-format descriptors, ack timing constants, and a simple VF compatibility classifier.

## Important APIs/Data Structures
CRC helpers, raw-message conversion helpers, `struct pfvf_field_format`, `struct pfvf_csr_format`, and inline `adf_vf_compat_checker`.

## Control Flow
The inline compatibility helper returns incompatible for zero, compatible for versions up to `ADF_PFVF_COMPAT_THIS_VERSION`, and unknown for newer peers.

## Dependencies
Depends on Linux types and the protocol constants in `adf_pfvf_msg.h`.

## Integration Points
Included by PF and VF protocol engines and low-level CSR transport code.

## Risks
Ack timing constants influence retry behavior in transport code; the compatibility helper also bakes in version policy centrally.

## Test/Build Signals
Build success and stable PF/VF negotiation behavior are the practical signals.
