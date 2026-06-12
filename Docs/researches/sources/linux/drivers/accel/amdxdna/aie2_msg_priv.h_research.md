# Research: sources/linux/drivers/accel/amdxdna/aie2_msg_priv.h

## Purpose
This private header defines the firmware mailbox protocol for the AIE2-based AMD XDNA driver. It enumerates opcodes and status codes and declares the packed request/response structures shared by the message, context, and error-handling code.

## Important APIs/data structures
- `enum aie2_msg_opcode`: firmware command space, spanning context management, telemetry, execution, runtime config, async event registration, protocol versioning, and app health.
- `enum aie2_msg_status`: status/error namespace covering AIE faults, management ERT failures, app ERT failures, and RTOS/runtime failures.
- Context-management structs: `create_ctx_req/resp`, `destroy_ctx_req/resp`, `map_host_buffer_req/resp`.
- Query structs: telemetry, AIE tile/version info, firmware/protocol version, column status, runtime config, and app health.
- Execution structs: `execute_buffer_req`, `exec_dpu_req`, `cmd_chain_*`, `sync_bo_req`, `config_debug_bo_req`.
- Async/error structs: `async_event_msg_req/resp`, `fatal_error_info`, `app_health_report`.

## Control flow
As a header, this file does not execute control flow directly, but it defines the message layouts that drive all mailbox interactions. Management commands use the smaller request/response structs, while execution commands can use either one-shot request unions (`union exec_req`) or device-memory-backed chain structures (`union exec_chain_req`). Feature-rich flows such as preempt/ELF NPU command lists and async error reporting are represented here as richer variable-length slot/buffer formats. The surrounding `.c` files branch on feature bits and opcode families, but this header is the canonical ABI they all serialize against.

## Dependencies
- Kernel integer types and packed-struct support.
- Bitfield macros such as `GENMASK()` used to define subfields in configuration words.

## Integration points
- Included directly by `aie2_message.c`, `aie2_ctx.c`, and `aie2_error.c`.
- Effectively defines the contract between the Linux driver and the device firmware/RTOS.
- Shapes command-buffer size assumptions in `aie2_ctx.c` and slot-filling logic in `aie2_message.c`.

## Risks
- ABI changes here are high risk because they must stay synchronized with firmware; even field reordering would be catastrophic.
- Several structs contain variable-length tails and packed layouts, which are especially sensitive to size/accounting mistakes.
- Status code spaces from multiple firmware components are merged into one enum, so collision or interpretation mistakes could confuse diagnostics.

## Test/build signals
- The heavy use of `__packed` is a build-time signal that wire layout matters more than natural alignment.
- Constants like `MAX_NUM_CUS`, `MAX_CHAIN_CMDBUF_SIZE`, `ASYNC_BUF_SIZE`, `MAX_DPU_ARGS_SIZE`, and `MAX_NPU_ARGS_SIZE` provide concrete limits that surrounding code should respect in tests.
- Because this file is shared internal ABI, full-driver compilation is an immediate check that all consumers still agree on symbol names and struct members.
