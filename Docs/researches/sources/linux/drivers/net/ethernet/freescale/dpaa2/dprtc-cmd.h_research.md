# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dprtc-cmd.h

## Purpose
This header defines the Management Complex command ABI for the DPAA2 Data Path Real Time Counter (DPRTC) object. It is not a runtime driver by itself; it supplies command IDs, command version encodings, and packed request/response payload layouts consumed by `dprtc.c`.

## Important APIs/data structures
The primary public surface is the set of `DPRTC_CMDID_*` macros. `DPRTC_CMD()` encodes base-version commands, while `DPRTC_CMD_V2()` encodes version 2 commands by shifting the command ID by `DPRTC_CMD_ID_OFFSET` and OR-ing the version.

Important packed payloads include `struct dprtc_cmd_open`, `struct dprtc_cmd_get_irq`, `struct dprtc_cmd_set_irq_enable`, `struct dprtc_cmd_set_irq_mask`, `struct dprtc_cmd_get_irq_status`, and `struct dprtc_cmd_clear_irq_status`. Response layouts are similarly small: `struct dprtc_rsp_get_irq_enable`, `struct dprtc_rsp_get_irq_mask`, and `struct dprtc_rsp_get_irq_status`.

## Control flow
There is no executable control flow in this header. The expected flow is that caller code allocates `struct fsl_mc_command`, fills its header with one of the `DPRTC_CMDID_*` values, casts `cmd.params` to the matching packed command structure, sends it through `mc_send_command()`, then casts the response buffer to the matching response structure when needed.

## Dependencies
The structures use Linux fixed-width endian typedefs such as `__le32`. The file depends on the Management Complex command transport contract that command parameters are laid out exactly as packed bytes in `cmd.params`.

## Integration points
`dprtc.c` is the direct consumer. Its wrappers use these definitions for open/close and IRQ enable, mask, status, and clear operations. `dprtc.h` publishes the higher-level prototypes and event constants that map onto the masks defined by these command packets.

## Risks
The main risk is ABI drift with firmware. All structures are packed and endian-tagged, so changing fields, padding, command versions, or command IDs would break MC communication. The `DPRTC_CMDID_SET_IRQ_MASK` command is explicitly version 2 while adjacent IRQ commands use base version, so version normalization would be risky.

## Test/build signals
This header is build-tested through `dprtc.c`. Useful signals are C compile coverage for packed struct names and endian types, plus runtime MC command success for DPRTC IRQ configuration paths. There are no standalone unit tests in this file.
