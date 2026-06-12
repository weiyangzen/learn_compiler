# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/inc/dmub_cmd.h

## Purpose
`dmub_cmd.h` is the packed host/firmware command ABI for AMD Display Microcontroller Unit B (DMUB/DMCUB). It defines the command IDs, subcommand IDs, fixed-size ring-buffer payloads, firmware metadata, boot/status scratch-register layouts, GPINT command format, trace-entry shape, and display feature payloads consumed by the DMUB service and firmware.

## Important APIs/Data Structures
The core ABI objects are `struct dmub_cmd_header`, `union dmub_rb_cmd`, `union dmub_rb_out_cmd`, `struct dmub_rb`, and the ring-buffer inline helpers near the end of the file. Every inbox and outbox command is built around a 64-byte command slot (`DMUB_RB_CMD_SIZE`), with `header.payload_bytes` describing the payload after the header.

Important status/control structures include `union dmub_fw_meta`, `struct dmub_fw_meta_info`, `union dmub_fw_boot_status`, `union dmub_fw_boot_options`, `union dmub_gpint_data_register`, and shared-state blocks such as `struct dmub_shared_state_feature_block`. The header also defines feature payloads for PSR, Panel Replay, Replay, ABM, AUX/HPD/DPIA, VBIOS control, idle optimization, clock manager, FAMS/FAMS2, IPS, cursor offload, fused IO, secure display, smart power OLED, and boot-time CRC.

The ring-buffer helpers are effectively the only functions in the header: `dmub_rb_empty`, `dmub_rb_num_outstanding`, `dmub_rb_num_free`, `dmub_rb_full`, `dmub_rb_push_front`, `dmub_rb_out_push_front`, `dmub_rb_front`, `dmub_rb_peek_offset`, `dmub_rb_out_front`, `dmub_rb_pop_front`, `dmub_rb_flush_pending`, `dmub_rb_init`, and `dmub_rb_get_return_data`.

## Control Flow
Command construction flows from a stable command type enum (`enum dmub_cmd_type` or `enum dmub_out_cmd_type`) into a packed 64-byte command union variant. Host code initializes a `struct dmub_rb`, checks capacity with the inline helpers, copies a command into the write pointer, advances the pointer modulo capacity, and later reads or pops entries from the read pointer. `dmub_rb_flush_pending` reads pending command memory back through volatile accesses to force posted writes to reach framebuffer memory before firmware consumes the queue.

GPINT control is separate from the ring buffer: host code writes `union dmub_gpint_data_register` to a hardware GPINT register and interprets firmware responses such as `DMUB_GPINT__STOP_FW_RESPONSE`. Scratch-register unions provide side-channel boot status and boot options.

## Dependencies
The header depends on Linux byte-order, type, string, and delay headers plus `atomfirmware.h`. It intentionally wraps `memcpy`, `memset`, `memcmp`, and `udelay` behind `dmub_*` macros so the same ABI definitions can be reused in host and firmware-oriented builds. It also relies on strict packing through `#pragma pack(push, 1)` around ABI structures.

## Integration Points
The DCN backend files in this work item use `union dmub_gpint_data_register`, `union dmub_fw_boot_status`, `union dmub_fw_boot_options`, and version macros from this header when issuing stop commands, checking boot state, and programming boot options. The service layer that owns inbox/outbox memory is expected to use the ring-buffer helpers and command unions defined here.

## Risks
This file is ABI-sensitive: changing enum IDs, structure order, bit positions, packing, or command size can break communication with existing firmware. Several structures encode version fields for backward compatibility, so callers must set the correct command version for multi-panel, external monitor, or feature-specific behavior. The ring-buffer helpers assume capacity and pointers are aligned to 64-byte command slots; malformed sizes or unsynchronized pointer updates can corrupt command exchange.

## Test/Build Signals
Build signals are primarily C compilation of all users that include this header and static layout assumptions such as command payloads fitting in `DMUB_RB_CMD_SIZE`. Runtime signals include successful DMUB boot status in scratch registers, working GPINT ACK/response exchange, inbox/outbox pointer movement, AUX/HPD notifications, and feature commands returning expected status through their command payloads or outbox entries.
