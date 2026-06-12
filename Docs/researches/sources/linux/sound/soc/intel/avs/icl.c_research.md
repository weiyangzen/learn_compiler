# Research: sources/linux/sound/soc/intel/avs/icl.c

## Purpose
Provides Ice Lake-style AVS DSP operations, including log-buffer discovery, D0ix policy, and an adjusted base-firmware loading path.

## Important APIs/data structures
Important pieces are `avs_icl_enable_logs()`, ICL memory-window slot descriptors, `avs_icl_log_buffer_offset()`, `avs_icl_d0ix_toggle()`, `avs_icl_set_d0ix()`, `avs_icl_load_basefw()`, and `avs_icl_dsp_ops`.

## Control flow
Log enabling allocates a firmware log-state payload sized by max library count and sends it through IPC. Log-buffer lookup reads MEMWND2 slot descriptors from the debug window and finds the per-core debug-log slot. D0ix policy wakes for pipeline-running IPCs and payload-bearing IPCs. Base firmware load temporarily allocates and starts a capture stream, increases `VS_LTRP` latency tolerance to avoid low-power entry during loading, delegates to HDA basefw loading, then restores stream and register state.

## Dependencies
Depends on debugfs for log enable, HDA stream allocation/preparation, AVS IPC, CNL interrupt handling, APL coredump/log status helpers, and common HDA firmware loading.

## Integration points
`core.c` assigns `avs_icl_dsp_ops` to ICL/JSL-like specs. Loader and IPC code call through this ops table for firmware load, D0ix, logs, and interrupt processing.

## Risks
MEMWND2 parsing assumes firmware-provided slot descriptors are valid and fit the asserted layout. The temporary capture stream and `VS_LTRP` restoration must be balanced on all errors. D0ix policy mistakes can either waste power or break DMA/IPCs.

## Test/build signals
Build signals are platform ops linkage. Runtime checks include firmware boot on ICL, trace log availability per core, D0ix transitions, and no leaked host stream after firmware load.
