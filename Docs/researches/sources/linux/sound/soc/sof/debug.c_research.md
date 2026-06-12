# Research: sources/linux/sound/soc/sof/debug.c

## Purpose
Provides SOF debugfs entries for DSP memory/register inspection, firmware profile visibility, memory usage IPC queries, firmware state exposure, DSP dumps, IPC dumps, and firmware exception handling.

## Important APIs/Data Structures
Exports `snd_sof_debugfs_add_region_item_iomem()`, `snd_sof_debugfs_buf_item()`, `snd_sof_dbg_memory_info_init()`, `snd_sof_dbg_init()`, `snd_sof_free_debug()`, `snd_sof_dsp_dbg_dump()`, and `snd_sof_handle_fw_exception()`. Uses `struct snd_sof_dfsentry` and debugfs file operations.

## Control Flow
Debugfs reads align IO to 32-bit boundaries, optionally use cached buffers when DSP is suspended, and copy data to userspace. Initialization creates `/sys/kernel/debug/sof`, firmware profile fields, platform memory maps, and `fw_state`. Memory info sends an IPC debug request after runtime resume and boot. Exception handling can retain D3 context, then emits IPC and DSP dumps.

## Dependencies
Depends on debugfs, runtime PM, SOF IPC debug commands, platform debug maps, and optional debugfs cache Kconfig.

## Integration Points
Called during core probe and error paths; platform ops provide debug memory maps and dump callbacks.

## Risks
Reading D0-only regions while suspended fails unless cache support is enabled. Dump suppression may hide repeated failures unless configured to print all.

## Test/Build Signals
Runtime signals include populated debugfs entries, readable `fw_profile`, `fw_state`, and panic dumps on firmware exceptions.
