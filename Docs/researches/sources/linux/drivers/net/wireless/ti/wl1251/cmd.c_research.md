# Research: sources/linux/drivers/net/wireless/ti/wl1251/cmd.c

## Purpose
This file implements WL1251 command-mailbox operations and higher-level firmware commands for ACX configure/interrogate, RX/TX data path enablement, join, power save, packet templates, scanning, virtual bitmap updates, and scan timeout configuration.

## Important APIs/Data Structures
- `wl1251_cmd_send()` writes a command buffer to `wl->cmd_box_addr`, triggers firmware, polls for command-complete interrupt, and ACKs it.
- `wl1251_cmd_interrogate()` sends `CMD_INTERROGATE` with an ACX header and then reads the response from the command mailbox.
- `wl1251_cmd_configure()` sends `CMD_CONFIGURE` with an ACX header and payload.
- Command helpers allocate/fill structures from `cmd.h`: `wl1251_cmd_vbm_update`, `cmd_enabledisable_path`, `cmd_join`, `wl1251_cmd_ps_params`, `wl1251_cmd_packet_template`, `wl1251_cmd_scan`, and `wl1251_cmd_trigger_scan_to`.

## Control Flow
The generic send path writes a DMA-capable, 4-byte-aligned command buffer, triggers `INTR_TRIG_CMD`, polls `ACX_REG_INTERRUPT_NO_CLEAR` until `WL1251_ACX_INTR_CMD_COMPLETE` or timeout, then ACKs the interrupt. Configure/interrogate set ACX id and payload length before sending. Interrogate reads the mailbox response back and checks `cmd.status`.

Specific commands follow simple allocation/fill/send/free flow. Join reverses the BSSID byte order into firmware fields and uses RX config/filter values from `wl`. Scan fills RX filter options, optionally raises priority when not associated, populates up to 16 channel descriptors, clamps SSID length, sends `CMD_SCAN`, then reads status from the command mailbox. Template and VBM helpers clamp or align variable payload sizes before sending.

## Dependencies
The file includes Linux allocation and Ethernet helpers, `wl1251.h`, register definitions, IO functions, power-save declarations, and ACX structures. It requires boot to have initialized `wl->cmd_box_addr`.

## Integration Points
- Used by `acx.c` for all ACX configure/interrogate helpers.
- Used by runtime code to enable/disable data paths, initiate joins/scans, set PS mode, install templates, and update beacon TIM virtual bitmap.
- Shares command ids and structures with `cmd.h`.

## Risks
- Command completion is polled with `msleep(1)` and a fixed 2000 ms timeout; interrupt loss or firmware stalls delay callers.
- `wl1251_cmd_send()` does not inspect `cmd->status`; individual commands must read/check status when needed.
- Scan uses `WARN_ON(n_channels > SCAN_MAX_NUM_OF_CHANNELS)` but still writes in a loop using `n_channels`, so oversized input can overrun the command structure.
- Several command buffers are allocated with plain `kzalloc_obj()` or `kzalloc()` while comments require DMA-compatible buffers; platform DMA constraints matter.
- BSSID byte reversal is firmware-specific and easy to break if command layout changes.

## Test/Build Signals
- Build verifies command ids, register constants, and command structures.
- Runtime signals are command timeout logs, command status errors, successful ACX init, scan completion, join initiation, and data-path enablement.
- Tests should include command-timeout handling, scan with max channels/SSID lengths, PS mode toggles, template size clamping, and ACX interrogate/configure status checks.
