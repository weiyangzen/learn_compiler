# Research: sources/linux/drivers/soundwire/intel_ace2x_debugfs.c

## Purpose
`intel_ace2x_debugfs.c` provides debugfs support for Intel ACE2.x SoundWire links. It dumps SHIM2 and vendor-specific registers and exposes writable knobs to override the bus master and slave data modes for debugging.

## Important APIs and Data Structures
- `intel_ace2x_debugfs_init()` creates the `intel-sdw` debugfs directory and files.
- `intel_ace2x_debugfs_exit()` recursively removes that directory.
- `intel_reg_show()` formats SHIM2, PCM sync, vendor clock, wake, IO, ACTMCTL, and optional microphone privacy registers.
- `intel_set_m_datamode()` and `intel_set_s_datamode()` update `bus->params.m_data_mode` and `bus->params.s_data_mode`.
- `struct sdw_intel` supplies SHIM pointers, Cadence bus state, and the debugfs dentry.

## Control Flow
When debugfs is enabled and the common Intel link startup calls the generation debugfs callback, the code creates three files: `intel-registers`, `intel-m-datamode`, and `intel-s-datamode`. Reading `intel-registers` allocates a fixed buffer, reads capability-derived PCM sync register counts, appends selected register/value pairs, prints the buffer through seq_file, and frees it. Writes to the data-mode files validate the requested mode, taint the kernel, and update current SoundWire bus parameters.

## Dependencies
This file depends on `CONFIG_DEBUG_FS`, Linux debugfs/seq_file helpers, MMIO access through `intel_readl()` and `intel_readw()`, SoundWire register definitions, Cadence debugfs initialization, and `struct sdw_intel` from `intel.h`.

## Integration Points
- The function declarations live in `intel.h` and are selected by `sdw_intel_lnl_hw_ops` in `intel_ace2x.c`.
- `intel_auxdevice.c` reaches this file indirectly through `sdw_intel_debugfs_init()` during link startup.
- The data-mode overrides alter parameters later consumed by `stream.c` port-prepare and transport programming.
- `sdw_cdns_debugfs_init()` is chained under the Intel debugfs directory.

## Risks
- The register dump uses a fixed `2 * PAGE_SIZE` buffer; large capability counts could truncate output.
- Data-mode writes intentionally change software state from userspace and taint the kernel, making subsequent stream behavior non-representative.
- Register reads assume the link is powered and SHIM pointers are valid; debugfs access during PM transitions can be sensitive.
- No explicit return value from `debugfs_create_*` calls is checked.

## Test and Build Signals
With `CONFIG_DEBUG_FS=y`, startup should create the Intel debugfs directory under the bus debugfs root. Reading `intel-registers` should succeed for ACE2.x hardware, including microphone privacy output only when `link_res->mic_privacy` is set. Writes above `SDW_PORT_DATA_MODE_STATIC_1` should return `-EINVAL`; valid writes should update bus parameters and taint the kernel.
