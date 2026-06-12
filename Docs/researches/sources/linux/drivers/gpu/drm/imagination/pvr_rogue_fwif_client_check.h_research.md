# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_client_check.h

## Purpose
This header validates the byte layout of the client workload command structures from `pvr_rogue_fwif_client.h`. It ensures geometry, fragment, compute, and transfer payloads remain compatible with firmware expectations.

## Important APIs/Data Structures
- `OFFSET_CHECK(type, member, offset)` verifies field positions.
- `SIZE_CHECK(type, size)` verifies total struct size.
- Checked structures include `rogue_fwif_geom_regs`, `rogue_fwif_cmd_geom`, `rogue_fwif_frag_regs`, `rogue_fwif_cmd_frag`, `rogue_fwif_compute_regs`, `rogue_fwif_cmd_compute`, `rogue_fwif_transfer_regs`, and `rogue_fwif_cmd_transfer`.

## Control Flow
There is no runtime behavior. Inclusion from `pvr_rogue_fwif_client.h` causes compile-time assertions to run for every checked command layout. A mismatch stops compilation.

## Dependencies
The file includes `<linux/build_bug.h>` and assumes the client command types have already been defined by the including header. It uses `offsetof`, `sizeof`, and `static_assert`.

## Integration Points
It protects the client CCB ABI consumed by firmware data masters. Any parser, command builder, or firmware command copier that relies on these structures benefits from the checks because invalid layout changes become build failures.

## Risks
- The checks guard layout but not semantic correctness of register values or feature gating.
- If firmware intentionally changes a command layout, these constants must be updated in lockstep with the firmware ABI.
- Passing builds can still hide bugs if userspace or stream parsing supplies malformed data that fits the checked layout.

## Test/Build Signals
- A successful kernel build is the direct signal that client command layouts match the asserted ABI.
- Failing assertions identify the affected field or struct.
- Runtime workload tests are still required for command semantics and feature-specific register programming.
