# Research: sources/linux/drivers/crypto/caam/dpseci.c

## Purpose
This file implements the Management Complex command wrappers for the DPSECI object, the DPAA2-secured datapath interface to CAAM/SEC hardware. It translates C structs into MC command payloads and decodes responses back into driver-visible attributes.

## Important APIs/Data Structures
- Session/control functions: `dpseci_open()`, `dpseci_close()`, `dpseci_enable()`, `dpseci_disable()`, `dpseci_reset()`, `dpseci_is_enabled()`.
- Attribute/query functions: `dpseci_get_attributes()`, `dpseci_get_rx_queue()`, `dpseci_get_tx_queue()`, `dpseci_get_sec_attr()`, `dpseci_get_api_version()`.
- Configuration functions: `dpseci_set_rx_queue()`, `dpseci_set_congestion_notification()`, `dpseci_get_congestion_notification()`.
- Uses command payload structs defined in `dpseci_cmd.h`.

## Control Flow
Each API follows the same pattern: zero a `struct fsl_mc_command`, encode the command header with `mc_encode_cmd_header()`, fill the command-specific payload fields (with endian conversion and bitfield helpers), call `mc_send_command()`, then decode any response data from `cmd.params`. The file contains almost no policy; it is a thin marshalling layer over the MC portal protocol.

## Dependencies
- FSL MC bus/core command APIs from `linux/fsl/mc.h`.
- Public object model in `dpseci.h`.
- Wire-format command IDs and payload layouts in `dpseci_cmd.h`.

## Integration Points
- Consumed by DPAA2 CAAM drivers that manage DPSECI objects.
- Bridges higher-level queue/security configuration code to the firmware-owned Management Complex.

## Risks
- Thin wrappers mean semantic validation is mostly delegated to firmware; malformed or unsupported values can round-trip to runtime MC errors rather than early software checks.
- Response decoding depends on exact command struct layout and version alignment with firmware.

## Test/Build Signals
- Build-time linkage to MC APIs is required.
- Runtime success is indicated by zero return codes from `mc_send_command()` and coherent attribute values from firmware.
