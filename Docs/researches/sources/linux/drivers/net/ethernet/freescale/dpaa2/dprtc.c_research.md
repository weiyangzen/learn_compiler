# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dprtc.c

## Purpose
This file implements thin C wrappers for the DPAA2 DPRTC Management Complex API. It opens and closes DPRTC sessions and controls one interrupt source by enabling it, setting masks, reading status, and clearing pending bits.

## Important APIs/data structures
Exported functions are `dprtc_open()`, `dprtc_close()`, `dprtc_set_irq_enable()`, `dprtc_get_irq_enable()`, `dprtc_set_irq_mask()`, `dprtc_get_irq_mask()`, `dprtc_get_irq_status()`, and `dprtc_clear_irq_status()`. Each function uses a stack `struct fsl_mc_command` and one packed command or response structure from `dprtc-cmd.h`.

The common input state is `struct fsl_mc_io *mc_io`, `cmd_flags`, and either a DPRTC object ID or an authenticated object `token`. Multi-byte payload fields are converted with `cpu_to_le32()` and `le32_to_cpu()`.

## Control flow
The open path encodes `DPRTC_CMDID_OPEN` with token zero, writes the object ID into `cmd.params`, sends the command, and extracts the returned token from the command header. Close encodes `DPRTC_CMDID_CLOSE` with the caller token and sends it without a response body.

IRQ setters encode their command, fill `irq_index` and value fields, then send the command. IRQ getters encode the command, send it, then reinterpret `cmd.params` as a response structure to return enable, mask, or status. `dprtc_get_irq_status()` also writes the caller-provided status mask into the command before reading the response, matching the MC status query ABI. `dprtc_clear_irq_status()` sends a write-one-to-clear status mask.

## Dependencies
The implementation depends on `<linux/fsl/mc.h>` for `struct fsl_mc_io`, `struct fsl_mc_command`, `mc_encode_cmd_header()`, `mc_send_command()`, and `mc_cmd_hdr_read_token()`. It depends on `dprtc.h` for public prototypes and `dprtc-cmd.h` for command IDs and payload layouts.

## Integration points
Consumers use `dprtc_open()` to obtain a token before invoking the rest of the API, then call `dprtc_close()` when done. IRQ users combine this file with `DPRTC_IRQ_INDEX` and event masks such as `DPRTC_EVENT_PPS`, `DPRTC_EVENT_ETS1`, and `DPRTC_EVENT_ETS2` from `dprtc.h`.

## Risks
The wrappers do not validate pointers, object IDs, tokens, IRQ indices, or event masks; they rely on callers and MC firmware to reject invalid input. Endian conversion is essential for mask and status values. Since command payloads are cast directly over `cmd.params`, any mismatch with `dprtc-cmd.h` would cause silent MC ABI corruption.

## Test/build signals
Compile signals include successful inclusion of the MC API and command structures. Runtime signals are MC return codes from open/close and IRQ commands. No local tests exist here; meaningful validation requires hardware or an MC transport capable of accepting DPRTC commands.
