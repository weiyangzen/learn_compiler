# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mca_v3_0.h

## Purpose
This header declares the MCA v3.0 RAS block objects exported by `mca_v3_0.c`.

## Important APIs/data structures
It declares `mca_v3_0_mp0_ras`, `mca_v3_0_mp1_ras`, and `mca_v3_0_mpio_ras`, all `struct amdgpu_mca_ras_block` objects.

## Control flow
The header contains no executable logic. It is a public declaration surface for ASIC/RAS initialization code.

## Dependencies
The header assumes `struct amdgpu_mca_ras_block` is visible to consumers through their include order. It does not include `amdgpu_mca.h` itself.

## Integration points
ASIC setup code can reference these extern objects when registering MP0, MP1, or MPIO MCA RAS support. The objects provide query-count operations and block matching through the implementation file.

## Risks
Because the header does not include the struct definition, include order matters for direct consumers. The broad extern declarations expose mutable global RAS block objects, so initialization code must treat them as shared driver state.

## Test/build signals
Successful compilation of users including this header is the primary signal. Runtime validation comes from RAS registration and error-count query paths using the declared objects.
