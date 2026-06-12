# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2.h

## Purpose
`mlxfw_mfa2.h` declares the public MFA2 parser interface used by the Mellanox firmware flashing FSM. It exposes the component object returned from parsed firmware and the lifecycle/query functions for an MFA2 file.

## Important APIs And Data Structures
- `struct mlxfw_mfa2_component` contains a component index, data pointer, and data size.
- `mlxfw_mfa2_check()` validates whether a firmware blob has an MFA2 signature.
- `mlxfw_mfa2_file_init()` and `mlxfw_mfa2_file_fini()` manage parser state.
- `mlxfw_mfa2_file_component_count()` counts components applicable to a PSID.
- `mlxfw_mfa2_file_component_get()` and `mlxfw_mfa2_file_component_put()` acquire and release component payloads.

## Control Flow
Consumers call `check`, initialize an MFA2 file wrapper, count PSID-matching components, fetch each component by index, pass component data to firmware flashing, put each component, and finally finalize the file wrapper. The implementation handles TLV parsing and decompression behind this API.

## Dependencies
- Linux firmware API for `struct firmware`.
- `mlxfw.h` for firmware flashing context and consumer expectations.
- Implementation in `mlxfw_mfa2.c` and TLV helpers.

## Integration Points
- `mlxfw_fsm.c` is the primary consumer and uses this API during devlink firmware flash.
- Device PSID from `struct mlxfw_dev` is passed to component count/get routines.
- Component index/data returned here become arguments to `struct mlxfw_dev_ops` callbacks.

## Risks
- Callers must pair every successful component get with component put, and file init with fini.
- The API returns `ERR_PTR()` on component get; consumers must not treat failures as nullable pointers.
- PSID size must match the firmware representation exactly.

## Test/Build Signals
- Build coverage comes from compiling `mlxfw_fsm.c` against this header and linking `mlxfw_mfa2.c`.
- Runtime signals include successful component enumeration and extraction during firmware flash.
- Negative tests should verify bad firmware, PSID mismatch, and malformed component errors propagate through the API.
