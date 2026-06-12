# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_msgs.c

## Purpose
This file parses HFI messages from firmware and dispatches them into core/session completions, V4L2 buffer callbacks, event notifications, firmware-version extraction, and system-error recovery triggers.

## Important APIs/Data Structures
Public functions are `hfi_process_msg_packet()` and `hfi_process_watchdog_timeout()`. Static handlers cover system init/property/ping/resource/idle/PC-prep messages, session init/load/start/stop/flush/buffer/property/end/abort completions, sequence-change events, release-buffer-reference events, and session/system errors. `struct hfi_done_handler` maps packet types to minimum sizes and callbacks.

## Control Flow
`hfi_process_msg_packet()` finds a handler by packet type, validates packet size, resolves session packets to `venus_inst` by hashed pointer session ID, and invokes the handler. Completion handlers set `core->error` or `inst->error` and complete wait objects. Buffer-done handlers convert HFI flags/picture types/timestamps into V4L2 callback arguments. Sequence-change parsing walks variable property payloads until all changed properties are consumed.

## Dependencies
The file depends on hash/list/slab, Qualcomm SMEM, vb2 V4L2, Venus core/HFI helpers, message packet definitions, and `hfi_parser()` for capability/property parsing.

## Integration Points
Low-level HFI transport calls this after dequeuing firmware responses. `hfi.c` waits on completions set here. `core.c` receives system-error/watchdog events through `core_ops`. Instance ops receive buffer completions and sequence-change notifications.

## Risks
Packet size and variable-payload parsing are critical. Unknown or stale session IDs can drop messages. Completion ordering affects synchronous waits. Firmware version parsing must complete core init when `min_fw` is required. Timestamp-invalid and EOS flag handling directly affects V4L2 semantics.

## Test/Build Signals
Build signals include message struct compatibility. Runtime signals include successful HFI init completion, firmware version population, buffer completion delivery, dynamic resolution-change events, flush callbacks, watchdog recovery, and absence of bad-packet-size logs.
