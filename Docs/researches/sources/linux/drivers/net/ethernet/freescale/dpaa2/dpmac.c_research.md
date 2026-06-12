# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpmac.c

## Purpose
`dpmac.c` implements the Linux-side Management Complex command wrappers for DPAA2 Data Path MAC objects. It provides a thin, synchronous C API that opens/closes DPMAC sessions, reads attributes/counters/API version, sets link state and MAC protocol, and requests batched statistics.

## Important APIs and Data Structures
- Public functions: `dpmac_open()`, `dpmac_close()`, `dpmac_get_attributes()`, `dpmac_set_link_state()`, `dpmac_get_counter()`, `dpmac_get_api_version()`, `dpmac_set_protocol()`, and `dpmac_get_statistics()`.
- Uses `struct fsl_mc_command` as the transport envelope for MC commands.
- Uses command payload structures from `dpmac-cmd.h` and semantic structures/enums from `dpmac.h`.
- Uses MC helpers `mc_encode_cmd_header()`, `mc_send_command()`, and `mc_cmd_hdr_read_token()`.
- Converts multi-byte fields with `cpu_to_le16/32/64` and `le16/32/64_to_cpu`.

## Control Flow
- Each wrapper initializes a zeroed `struct fsl_mc_command`, encodes the command header with command ID, flags, and token, fills command params when needed, calls `mc_send_command()`, then decodes response params if the send succeeds.
- `dpmac_open()` sends an object ID without a token and retrieves the returned session token from the command header.
- `dpmac_get_attributes()`, `dpmac_get_counter()`, and `dpmac_get_api_version()` decode response payloads after successful command completion.
- `dpmac_set_link_state()` encodes options/rate/up/state-valid/supported/advertising fields and sends without a response decode.
- `dpmac_get_statistics()` passes two DMA IOVA addresses plus a counter count to firmware, which is expected to write results through DMA.

## Dependencies
- Includes `linux/fsl/mc.h` for MC transport and command helper APIs.
- Includes local public `dpmac.h` and private command ABI `dpmac-cmd.h`.
- Relies on firmware-side DPMAC object support and valid MC portals/tokens supplied by callers such as the DPAA2 MAC/PHY integration layer.

## Integration Points
- Used by DPAA2 MAC support code to manage DPMAC objects connected to Ethernet or switch ports.
- Link-state updates propagate PHY/phylink state into firmware via `dpmac_set_link_state()`.
- Counter/statistics functions feed ethtool or netdev statistics consumers in related DPAA2 MAC code.
- Protocol reconfiguration exposes firmware support for changing MAC interface mode.

## Risks
- The wrappers perform little semantic validation; invalid tokens, unsupported protocols, incompatible firmware versions, or invalid DMA addresses are reported only by MC command failure or later hardware behavior.
- `dpmac_get_statistics()` trusts caller-provided IOVAs and count; incorrect mapping or buffer size can cause firmware DMA faults or memory corruption.
- Link-state bitfields rely on zero-initialized command storage because `dpmac_set_field()` only ORs bits.
- Counter IDs are passed as a single byte; enum expansion beyond firmware expectations would need command ABI changes.

## Test/Build Signals
- Build requires `dpmac.h`, `dpmac-cmd.h`, and `linux/fsl/mc.h` to agree on command structures and helper prototypes.
- Runtime tests should open a DPMAC object, query attributes/API version, set link state through up/down/autoneg combinations, read representative counters, change protocol where firmware permits, and close the token.
- DMA statistics tests should validate that requested counter IDs and returned values are written to the expected mapped buffers without IOMMU faults.
