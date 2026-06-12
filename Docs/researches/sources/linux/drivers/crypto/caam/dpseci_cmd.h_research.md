# Research: sources/linux/drivers/crypto/caam/dpseci_cmd.h

## Purpose
This header defines the wire-format command IDs, versioning scheme, bitfield helpers, and packed payload structures used to communicate with DPSECI objects over the FSL Management Complex command portal.

## Important APIs/Data Structures
- Version macros: `DPSECI_VER_MAJOR`, `DPSECI_VER_MINOR`, `DPSECI_VERSION`.
- Command encoding helpers: `DPSECI_CMD_V1`, `DPSECI_CMD_V2`, `DPSECI_CMDID_*`.
- Bitfield helpers: `DPSECI_MASK()`, `dpseci_set_field()`, `dpseci_get_field()`.
- Payload structs: `struct dpseci_cmd_open`, `struct dpseci_rsp_is_enabled`, `struct dpseci_rsp_get_attributes`, `struct dpseci_cmd_queue`, `struct dpseci_rsp_get_tx_queue`, `struct dpseci_rsp_get_sec_attr`, `struct dpseci_rsp_get_api_version`, `struct dpseci_cmd_congestion_notification`.

## Control Flow
No runtime control flow exists here. `dpseci.c` populates and reads these structures directly inside `struct fsl_mc_command.params`, using the field helpers to encode sub-byte values.

## Dependencies
- Assumes kernel endian integer types and generic bit macros are already available through includers.

## Integration Points
- Internal companion to `dpseci.c`; external callers typically use `dpseci.h` instead.
- Represents the firmware ABI boundary for this subset.

## Risks
- Structure packing and endian annotations must remain exact; any drift breaks MC protocol compatibility.
- Command version bumps require synchronized updates with both firmware and wrapper code.

## Test/Build Signals
- No runtime tests live here.
- Correctness surfaces indirectly through successful MC command exchange.
