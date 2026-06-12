# Research: sources/linux/include/sound/sof/trace.h

## Purpose
Defines SOF IPC3 trace DMA setup, trace position, trace filter payloads, and panic/oops classification constants.

## Important APIs/Data Structures
- Structures: `sof_ipc_dma_trace_params`, `sof_ipc_cmd_hdr`, `sof_ipc_host_buffer`, `sof_ipc_dma_trace_params_ext`, `sof_ipc_dma_trace_posn`, `sof_ipc_reply`, `sof_ipc_trace_filter_elem`, `sof_ipc_trace_filter`, `sof_ipc_panic_info`, `sof_ipc_hdr`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_TRACE_H__`, `SOF_TRACE_FILENAME_SIZE`, `SOF_IPC_TRACE_FILTER_ELEM_SET_LEVEL`, `SOF_IPC_TRACE_FILTER_ELEM_BY_UUID`, `SOF_IPC_TRACE_FILTER_ELEM_BY_PIPE`, `SOF_IPC_TRACE_FILTER_ELEM_BY_COMP`, `SOF_IPC_TRACE_FILTER_ELEM_FIN`, `SOF_IPC_PANIC_MAGIC`, `SOF_IPC_PANIC_MAGIC_MASK`, `SOF_IPC_PANIC_CODE_MASK`, `SOF_IPC_PANIC_MEM`, `SOF_IPC_PANIC_WORK`, `SOF_IPC_PANIC_IPC`, `SOF_IPC_PANIC_ARCH`, and 8 more.

## Control Flow
The host configures trace DMA parameters, polls or receives position records, applies optional filters, and decodes panic codes using the magic/mask constants.

## Dependencies
Direct includes: `<sound/sof/header.h>`, `<sound/sof/stream.h>`.

## Integration Points
Depends on SOF stream position types and supports SOF debugfs/logging, panic reporting, and firmware trace collection.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
