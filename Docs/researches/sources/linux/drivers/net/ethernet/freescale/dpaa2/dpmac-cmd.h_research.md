# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpmac-cmd.h

## Purpose
`dpmac-cmd.h` defines the binary Management Complex command ABI for Data Path MAC objects. It maps DPMAC operations to command IDs, command versions, packed command/response parameter structures, and bitfield helpers used by `dpmac.c`.

## Important APIs and Data Structures
- Version constants identify DPMAC API 4.4 and command encoding versions 1 and 2.
- `DPMAC_CMD()` and `DPMAC_CMD_V2()` combine command IDs with command-version bits using `DPMAC_CMD_ID_OFFSET`.
- Command IDs cover open/close, API version, attributes, link state, counters, protocol change, and batched statistics.
- `DPMAC_MASK`, `dpmac_set_field()`, and `dpmac_get_field()` encode/decode sub-byte command fields.
- Structures mirror firmware payload layout: `dpmac_cmd_open`, `dpmac_rsp_get_attributes`, `dpmac_cmd_set_link_state`, `dpmac_cmd_get_counter`, `dpmac_rsp_get_counter`, `dpmac_rsp_get_api_version`, `dpmac_cmd_set_protocol`, and `dpmac_cmd_get_statistics`.

## Control Flow
- The header has no executable flow.
- `dpmac.c` allocates `struct fsl_mc_command`, sets its encoded header with a `DPMAC_CMDID_*`, casts `cmd.params` to one of these structs, fills little-endian fields, sends the command, and decodes the response with the matching response struct.

## Dependencies
- Uses kernel integer/endian types such as `__le16`, `__le32`, `__le64`, and bitfield helpers such as `GENMASK`.
- Depends on MC command conventions from `linux/fsl/mc.h` indirectly through implementation users.

## Integration Points
- Private to the DPMAC MC wrapper implementation in `dpmac.c`.
- Must match public semantic types in `dpmac.h`: link state, attributes, counters, protocol enum, and statistics DMA parameters.
- Interacts with firmware command versioning; `SET_LINK_STATE` uses command version 2 while most commands use base version.

## Risks
- Structure layout and endian annotations are firmware ABI critical; padding, field order, or command version mistakes can corrupt MC requests.
- `dpmac_set_field()` ORs into the target byte and does not clear existing bits; command structs must be zero-initialized before use, as `dpmac.c` does with `struct fsl_mc_command cmd = { 0 }`.
- API version constants are descriptive and not actively checked in `dpmac.c`; callers must query/validate firmware compatibility where needed.

## Test/Build Signals
- Compile coverage comes through `dpmac.c`; unresolved `DPMAC_CMDID_*` or struct-field mismatch indicates ABI drift.
- Runtime validation should issue every wrapped command against compatible MC firmware and compare returned attributes, counters, API version, and link-state behavior.
- Endianness-sensitive tests should inspect encoded command buffers for known inputs, especially link-state flags and DMA IOVA statistics fields.
