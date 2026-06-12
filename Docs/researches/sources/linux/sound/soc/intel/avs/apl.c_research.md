# Research: sources/linux/sound/soc/intel/avs/apl.c

## Purpose
This file provides Apollo Lake cAVS platform-specific DSP operations for interrupt handling, firmware logging, coredump capture, and D0IX low-power decisions.

## Important APIs/Data Structures
- `avs_apl_dsp_interrupt()` services AVS ADSP IPC interrupt status and delegates to Skylake IPC handling.
- `avs_apl_enable_logs()` builds `avs_apl_log_state_info` and sends log enable configuration through IPC when debugfs is enabled.
- `avs_apl_log_buffer_status()` drains firmware log buffers and advances read pointers.
- `avs_apl_coredump()` captures firmware registers and optional stack dump into `dev_coredumpv()`.
- `avs_apl_d0ix_toggle()` and `avs_apl_set_d0ix()` control low-power firmware transition eligibility.
- `avs_apl_dsp_ops` wires APL-specific and shared HDA/SKL helpers into the platform ops table.

## Control Flow
Interrupt handling reads ADSPIS and processes IPC interrupts when set. Log enable allocates a variable-size config based on DSP core count and resource mask, fills per-core priorities, sends IPC, and frees the buffer. Log status reads the circular log layout, handles wrap-around, dumps log data to the trace consumer if active, and writes the firmware read pointer to the write pointer. Coredump first copies firmware registers, then drains pending logs until a stackdump entry is available or timeout occurs, appending stack data before submitting a device coredump. D0IX scheduling permits wake transitions and otherwise requires no active paths or all gateway copiers to use low-power buffers.

## Dependencies
The file depends on AVS internal headers `avs.h`, `debug.h`, `messages.h`, `path.h`, `registers.h`, and `topology.h`, plus HDA register access and Linux devcoredump/slab APIs. Debug logging support depends on `CONFIG_DEBUG_FS`.

## Integration Points
`avs_apl_dsp_ops` is referenced through `avs_spec` platform descriptors elsewhere in AVS. It reuses common helpers such as `avs_dsp_core_power/reset/stall`, `avs_hda_load_basefw`, `avs_hda_load_library`, `avs_skl_log_buffer_offset`, and `avs_skl_ipc_interrupt`. D0IX decisions inspect the global AVS path list populated by topology/path management.

## Risks
Log and coredump paths rely on firmware-provided read/write pointers and stack sizes; bad values can truncate or overrun expected dump content unless upstream bounds are correct. `avs_apl_lp_streaming()` walks path/module lists under a spinlock and assumes the nested topology objects are stable. D0IX eligibility can be wrong if copier gateway attributes are missing or stale. Log enable validates only the highest set resource bit against core count.

## Test/Build Signals
Build signals include successful AVS build with and without debugfs. Runtime signals include handled IPC interrupts, readable firmware logs, coredumps appearing through devcoredump on firmware error, and D0IX IPCs succeeding without disrupting active low-power-capable streams.
