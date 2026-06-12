# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.h

## Purpose

This header defines HDCP constants, message opcodes, small protocol structs, and public entry points for MHDP8546 HDCP support.

## Important APIs/Data Structures

- HDCP status macros describe receiver count, receiver ID length, status size, authentication bit, and last-error extraction.
- Configuration macros cover HDCP 1.4-only, 2.2-only, all versions, and disabled state.
- Message opcode enums name secure mailbox commands such as transport configuration, public key setup, KM response, receiver-ID validation, and status changes.
- `struct cdns_hdcp_pairing_data` stores receiver ID, `m`, `km`, and `ekh` pairing fields.
- `struct cdns_hdcp_tx_public_key_param` stores DLP public key components.
- Public functions are `cdns_mhdp_hdcp_enable()`, `cdns_mhdp_hdcp_disable()`, and `cdns_mhdp_hdcp_init()`.

## Control Flow

- The implementation includes this header to encode and decode firmware HDCP mailbox transactions.
- Core code calls the public init/enable/disable functions only after determining whether HDCP hardware resources are available.
- Authentication selects the message opcodes declared here depending on requested content type and HDCP version.

## Dependencies

- Includes `cdns-mhdp8546-core.h` for `struct cdns_mhdp_device` and shared firmware event definitions.
- Depends on DRM content-protection constants in the implementation.

## Integration Points

- This header is the boundary between the core DP bridge driver and the optional HDCP implementation.
- The declared message constants must match the firmware ABI used by the secure mailbox.

## Risks

- Opcode or structure-size mismatches with firmware would cause authentication failures that may only appear as generic status errors.
- The header exposes protocol details but not ownership rules; callers still need to obey core mailbox and HDCP mutex conventions.
- Public key/pairing structs are defined but only useful if future code populates them correctly.

## Test/Build Signals

- Successful compilation of `cdns-mhdp8546-hdcp.c` validates all prototypes and shared type visibility.
- HDCP 1.4 and 2.2 authentication testing validates opcode compatibility with firmware.
