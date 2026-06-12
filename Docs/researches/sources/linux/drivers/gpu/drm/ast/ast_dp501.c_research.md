# Research: sources/linux/drivers/gpu/drm/ast/ast_dp501.c

## Purpose
`ast_dp501.c` supports the external DP501 DisplayPort transmitter, including firmware loading/backup, mailbox handshakes, DVO/analog initialization, connector detection, EDID reads, and encoder control.

## Important APIs/Data Structures
- `MODULE_FIRMWARE("ast_dp501_fw.bin")` declares optional firmware.
- Mailbox helpers send commands/data through VGA indexed registers with ACK/NACK polling.
- `ast_backup_fw()` copies firmware from P2A-visible memory into a driver buffer.
- `ast_init_3rdtx()` initializes SIL164/DVO, DP501 firmware, embedded firmware, or analog fallback depending on gen4/gen5 transmitter state.
- `ast_dp501_output_init()` creates a DisplayPort connector and TMDS encoder.

## Control Flow
If firmware is not already running, `ast_launch_m68k()` chooses a boot address from DRAM configuration, copies backed-up or requested firmware, starts the M68K firmware, and updates scratch/reserved-buffer state. Detection validates firmware version and monitor-present bits via P2A memory or reserved firmware buffer. Encoder enable/disable sends DP501 video-output commands. Connector mode probing reads EDID through firmware memory or supplies fallback modes.

## Dependencies
It depends on firmware loading, delay APIs, DRM EDID/connector/encoder helpers, P2A MMIO helpers, PCI-reserved buffer mappings populated by generation files, and transmitter detection state.

## Integration Points
`ast_2300_detect_tx_chip()` can back up firmware and set `AST_TX_DP501`; generation POST calls `ast_init_3rdtx()`; shared mode config initializes this output when selected.

## Risks
Firmware size/copy loops assume 32-bit aligned data. Non-P2A paths require `dp501_fw_buf`; if reserved buffer mapping fails, connection detection fails. ACK/NACK handshakes can time out and silently disable output commands.

## Test/Build Signals
Test systems with backed-up firmware, firmware loaded from `ast_dp501_fw.bin`, embedded firmware, P2A and non-P2A access, EDID reads, hotplug detection, and video enable/disable.
