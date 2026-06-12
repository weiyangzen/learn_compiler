# Research: sources/linux/drivers/platform/x86/amd/pmc/mp1_stb.c

## Purpose
`mp1_stb.c` implements AMD MP1 Smart Trace Buffer support for PMC S2Idle diagnostics. It can read a legacy SMN FIFO or an enhanced spill-to-DRAM telemetry buffer through the S2D message port.

## Important APIs/Data Structures
Important controls are module parameters `enable_stb` and `dump_custom_stb`, `enum s2d_arg`, and `struct amd_stb_v2_data`. Public helpers are `amd_stb_write()`, `amd_stb_read()`, and `amd_stb_s2d_init()`. Debugfs file operations expose `stb_read`.

## Control Flow
`amd_stb_s2d_init()` is called by PMC probe. If STB is enabled, it chooses legacy FIFO or enhanced S2D support based on CPU ID/model, creates debugfs `stb_read`, initializes S2D register offsets, queries telemetry size, DRAM size, and physical address, then maps the buffer. Legacy reads copy 4096 SMN FIFO words. Enhanced reads write a dummy postcode, optionally force-flush S2D data, query sample count, and copy a ring-buffer view from mapped DRAM.

## Dependencies
The file depends on AMD SMN read/write helpers, PMC SMU command transport, debugfs, user-copy helpers, boot CPU feature/model data, and mapped DRAM telemetry supplied by firmware.

## Integration Points
PMC core writes STB postcodes around S2Idle prepare/check/restore and initializes this file's debugfs interface. `amd_pmc_send_cmd()` is reused with `dev->msg_port = MSG_PORT_S2D` for enhanced telemetry.

## Risks
STB is disabled by default and depends on CPU-specific S2D message IDs. Failing to restore `msg_port` after S2D operations could break normal PMC commands. Ring-buffer copying depends on firmware-reported sample counts and sizes.

## Test/Build Signals
Runtime tests should enable `enable_stb`, confirm debugfs `stb_read` creation, read legacy FIFO on unsupported enhanced systems, read enhanced DRAM telemetry on supported systems, verify S2D command failures are handled, and confirm S2Idle marker writes succeed.
