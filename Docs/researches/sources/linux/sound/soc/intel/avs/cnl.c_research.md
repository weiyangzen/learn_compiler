# Research: sources/linux/sound/soc/intel/avs/cnl.c

## Purpose
Provides Cannon Lake-style AVS DSP operations, especially IPC interrupt handling and DSP ops wiring.

## Important APIs/data structures
Important APIs are `avs_cnl_ipc_interrupt()`, `avs_cnl_dsp_interrupt()`, and exported `const struct avs_dsp_ops avs_cnl_dsp_ops`. It uses CNL HIPC register offsets and common AVS reply processing.

## Control flow
The DSP interrupt handler reads ADSPIS and dispatches IPC events. The IPC handler masks HIPC done/busy interrupts, handles ACK-DONE by completing `done_completion`, handles DSP responses by reading primary/extension registers and calling `avs_dsp_process_response()`, acknowledges busy/done bits, polls for propagation, and re-enables interrupts.

## Dependencies
Depends on HDA ADSP register helpers, AVS messages/register definitions, and common DSP functions from `dsp.c`, `loader.c`, and debug/coredump support.

## Integration points
`core.c` assigns this ops table to CNL-family PCI IDs. `ipc.c` relies on the completions and response processing driven by this interrupt path.

## Risks
The HIPC acknowledgment sequence is register-order sensitive. Failure to re-enable control bits or clear target busy/done bits can deadlock IPC. Polling ignores the return value after response acknowledgment, so hardware propagation issues may only surface as later IPC timeouts.

## Test/build signals
Build signal is successful linking of the CNL ops table into AVS specs. Runtime signals include handled IPC interrupts, completed firmware-ready notifications, and lack of IPC timeout/recovery events.
