# Research: sources/linux/drivers/input/mouse/cypress_ps2.c

## Purpose

This file implements the PS/2 Cypress Trackpad protocol for the Linux `psmouse` stack. It detects Cypress devices, sends Cypress extension commands, queries firmware and metrics, switches the device to absolute pressure mode, parses absolute packets, reports semi-multitouch input, and wires Cypress-specific reconnect, rate, cleanup, and disconnect callbacks into `struct psmouse`.

## Important APIs and Data Structures

The public entry points are `cypress_detect()` and `cypress_init()`. Internal command helpers include `cypress_ps2_sendbyte()`, `cypress_ps2_ext_cmd()`, `cypress_send_ext_cmd()`, and `cypress_verify_cmd_state()`. Device setup uses `cypress_query_hardware()`, `cypress_read_fw_version()`, `cypress_read_tp_metrics()`, `cypress_set_absolute_mode()`, and `cypress_set_input_params()`.

Packet handling centers on `struct cytp_data`, `struct cytp_report_data`, and `struct cytp_contact` from the header. `cypress_get_finger_count()` decodes the Cypress absolute packet header. `cypress_parse_packet()` extracts one or two contact coordinates and pressure. `cypress_process_packet()` assigns MT slots and reports buttons. `cypress_validate_byte()` adjusts expected packet size after the first byte, and `cypress_protocol_handler()` completes packets for the `psmouse` framework.

## Control Flow

Detection sends `CYTP_CMD_READ_CYPRESS_ID` through four encoded PS/2 set-resolution nibbles followed by a status/info command. The expected signature is `0x33 0xCC`. Initialization allocates `struct cytp_data`, resets the device, queries firmware/metrics, enters absolute-with-pressure mode, configures input capabilities, and installs protocol callbacks.

The extension command flow encodes a command into four two-bit nibbles and sends them through PS/2 extension command sequences. Commands are retried and validated against status bits, resolution values, and sample rates unless the command has custom validation.

Runtime packet flow is byte-oriented. The first byte is validated, zero packets trigger a leave report, and packet size is selected based on finger count and pressure mode. Once enough bytes arrive, the parser reports up to two MT contacts, tracks total finger count for semi-MT emulation, reports left/right/middle buttons, and syncs input state. Reconnect resets and redetects the device before returning to absolute mode.

## Dependencies

The file depends on Linux serio/libps2/psmouse APIs, input and input-mt APIs, scheduler/wait headers, and `cypress_ps2.h` for command encodings, packet bit definitions, constants, and private data structures.

## Integration Points

`cypress_detect()` is called by the broader `psmouse` detection machinery. `cypress_init()` binds Cypress-specific callbacks to the `psmouse` instance: protocol handler, rate setter, disconnect, reconnect, cleanup, and private data. The input device exposed is still the existing `psmouse->dev`, with Cypress-specific absolute and MT capabilities added.

## Risks

PS/2 command sequencing is fragile: failed extension bytes require recovery bytes, and command validation depends on standard PS/2 status responses. Firmware version 11 and newer deliberately disable metric reads due to known bogus responses. Packet-size switching from the first byte can desynchronize if the first byte is misclassified. The device reports semi-MT with at most two coordinate slots even when finger count can encode more fingers. Tap handling suppresses left-click reporting for multi-finger tap packets so button-zone semantics depend on higher layers.

## Test and Build Signals

Build signals include successful compilation with `psmouse` and libps2 definitions and no missing `cypress_detect`/`cypress_init` references. Runtime signals include successful signature detection, absolute mode command success, correct input capabilities, stable packet parsing under one- and two-finger touches, correct finger-count emulation for three to five fingers, and reconnect behavior after reset or resume. Debug logs around command failures and wrong report lengths are important diagnostic signals.
