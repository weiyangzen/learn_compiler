# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/dpdmai.c

## Purpose
This file implements the Management Complex command marshalling layer for DPDMAI objects. It is a transport/helper layer rather than a DMA engine itself: it packages open/close/reset/enable/queue-query/queue-configure operations into `fsl_mc_command` messages and sends them through an `fsl_mc_io` portal.

## Important APIs/Data Structures
- Internal wire-format structs `dpdmai_rsp_get_attributes`, `dpdmai_cmd_queue`, `dpdmai_rsp_get_tx_queue`, `dpdmai_cmd_open`, and `dpdmai_cmd_destroy` map MC command payloads and responses.
- Exported helpers `dpdmai_open()`, `dpdmai_close()`, `dpdmai_destroy()`, `dpdmai_enable()`, `dpdmai_disable()`, `dpdmai_reset()`, `dpdmai_get_attributes()`, `dpdmai_set_rx_queue()`, `dpdmai_get_rx_queue()`, and `dpdmai_get_tx_queue()` are all exported with `EXPORT_SYMBOL_GPL`.
- `mc_encode_cmd_header()`, `mc_send_command()`, and `mc_cmd_hdr_read_token()` are the fundamental MC bus APIs used by every helper.

## Control Flow
Every function follows the same control pattern:
1. Zero-initialize `struct fsl_mc_command`.
2. Encode a command header with command ID, flags, and possibly a token.
3. Cast `cmd.params` to a command-specific payload struct and fill little-endian fields when needed.
4. Send the command through `mc_send_command()`.
5. For getter APIs, parse the same `cmd.params` buffer as a response struct and convert fields back to CPU endianness.

The most important runtime users are `dpaa2_qdma_setup()` and `dpaa2_dpdmai_bind()` in `dpaa2-qdma.c`, which rely on this file for all object discovery and queue binding.

## Dependencies
- Management Complex core headers from `<linux/fsl/mc.h>`.
- Endianness conversion helpers and types from standard Linux headers.
- `FIELD_GET()` from `<linux/bitfield.h>` for decoding queue destination type.

## Integration Points
- Acts as the control-plane companion to `dpaa2-qdma.c`.
- Interfaces directly with MC firmware via `fsl_mc_io`.
- Exports GPL symbols, so the command helpers can be reused by other code that needs DPDMAI control.

## Risks
- Because request and response payloads are overlaid onto a single `cmd.params` buffer, field definitions must match firmware exactly.
- Error handling is intentionally thin: MC transport errors are simply returned upward, so recovery policy is delegated to callers.
- Token lifetime matters. Callers must not reuse a token after `dpdmai_close()` or `dpdmai_destroy()`.

## Test/Build Signals
- Build signals include successful linkage against MC bus support and absence of struct/prototype drift with `dpdmai.h`.
- Runtime signals are successful command submission and valid parsed attributes/FQIDs in the qDMA probe path.
- Firmware mismatch or transport failures surface immediately as nonzero returns from these helpers.
