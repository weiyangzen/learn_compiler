# Research: sources/linux/drivers/media/platform/amphion/vpu_rpc.c

## Purpose

This file implements the generic RPC ring-buffer transport helpers and selects firmware interface operation tables for Amphion VPU cores. It provides command-buffer write and message-buffer read logic shared by encoder and decoder adapters, validates firmware memory regions through the active interface, and returns the `vpu_iface_ops` table for a core or instance.

## Important APIs/Data Structures

- `vpu_rpc_check_buffer_space()` computes available write/read space in a firmware ring descriptor.
- `vpu_rpc_send_cmd_buf()` writes a `struct vpu_rpc_event` into the shared command ring using the firmware header word format.
- `vpu_rpc_check_msg()` and `vpu_rpc_receive_msg_buf()` validate and read events from the shared message ring.
- `imx8q_rpc_ops[]` maps i.MX8Q encoder cores to Windsor operations and decoder cores to Malone operations, plus common i.MX8Q boot/power/memory hooks.
- Public selectors are `vpu_core_get_iface()` and `vpu_inst_get_iface()`.
- `vpu_iface_check_memory_region()` delegates reserved-memory validation to the active interface.

## Control Flow

- Core probe asks for interface private-data size, initializes RPC memory, configures system/log buffers, and later calls interface operations through inline wrappers in `vpu_rpc.h`.
- Command submission calls `vpu_rpc_send_cmd_buf()` through `ops->send_cmd_buf`; after data is written and `desc->wptr` is updated, mailbox code triggers firmware.
- Message work calls `vpu_rpc_receive_msg_buf()` through `ops->receive_msg_buf`; it checks enough words are available, decodes header index/num/id, copies data words, and advances `desc->rptr` after a memory barrier.
- Interface selection in `vpu_get_iface()` uses parent platform type and requested core type. For i.MX8QXP/i.MX8QM it returns entries from `imx8q_rpc_ops`.
- Instance selection returns the bound core interface when available, otherwise uses the instance type and parent platform to support pre-core format checks.

## Dependencies

- Uses `vpu_imx8q.c` hooks for platform boot, power, firmware-load, codec, format, and memory checks.
- Uses `vpu_malone.c` for decoder-specific RPC operations.
- Uses Windsor encoder functions declared in `vpu_windsor.h`, outside this listed set, for encoder-specific operations.
- Depends on `vpu_rpc.h` for `struct vpu_shared_addr`, `struct vpu_rpc_event`, descriptors, and interface operation definitions.

## Integration Points

- `vpu_core.c` uses interface selectors and wrappers for probe, firmware boot, memory validation, versioning, and max instance count.
- `vpu_cmds.c` uses command packing and command-buffer send hooks.
- `vpu_msgs.c` uses message receive, conversion, and unpack hooks.
- `vdec.c` and `venc.c` use stream-buffer, parameter, input-frame, and memory-resource hooks through wrappers.
- Format helpers use `vpu_inst_get_iface()` indirectly to filter V4L2 formats before a core is bound.

## Risks

- Ring-buffer space calculation must match firmware semantics. Incorrect full/empty handling can overwrite unread messages or reject valid commands.
- `cmd->hdr.num` is capped before write; malformed firmware `msg->hdr.num` is checked during read, but dropped/invalid messages can desynchronize command waits.
- `enum vpu_core_type` values are sparse (`DEC` is `0x10`), so `imx8q_rpc_ops` indexing depends on a sparse designated initializer and the explicit size check.
- Encoder operations come from Windsor code outside this listed subset; changes there can affect assumptions in generic RPC dispatch.
- Memory barriers around pointer updates are required for firmware/CPU visibility.

## Test/Build Signals

- Build signal: `imx8q_rpc_ops` resolves all Malone and Windsor function pointers and generic wrappers compile.
- Probe signal: interface initialization sets command/message descriptors and reserved memory validation succeeds.
- Command signal: command ring wptr advances and firmware receives command mailbox notifications.
- Message signal: message ring rptr advances and events reach `vpu_msgs.c` with correct index/id/num/data.
