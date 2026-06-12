# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_ddc.c

## Purpose
This file is the HDCP DDC/AUX transport layer. It maps HDCP 1.x and 2.x protocol messages to HDMI I2C offsets or DP DPCD addresses and exposes typed read/write helpers used by execution code.

## Important APIs/Data Structures
- `enum mod_hdcp_ddc_message_id` enumerates HDCP 1.4 and HDCP 2.2 message transactions.
- `hdcp_i2c_offsets[]` and `hdcp_dpcd_addrs[]` encode the transport address map.
- Public helpers include `mod_hdcp_read_bksv()`, `mod_hdcp_read_bcaps()`, `mod_hdcp_read_r0p()`, `mod_hdcp_read_ksvlist()`, `mod_hdcp_read_hdcp2version()`, `mod_hdcp_read_rxcaps()`, `mod_hdcp_read_rxstatus()`, all major HDCP 2.x message reads/writes, `mod_hdcp_clear_cp_irq_status()`, and `mod_hdcp_write_poll_read_lc_fw()`.
- `struct mod_hdcp_ddc_funcs` supplies I2C, DPCD, and atomic write/poll/read callbacks.

## Control Flow
Low-level `read()` and `write()` choose DP AUX/DPCD or HDMI I2C based on `is_dp_hdcp(hdcp)`. DP accesses are chunked to `HDCP_MAX_AUX_TRANSACTION_SIZE`; HDMI writes prepend the register offset into `hdcp->buf`. Higher-level helpers select the message ID, buffer pointer, and size, with DP HDCP 2.x helpers skipping or injecting message ID bytes according to protocol framing.

## Dependencies
The file includes `hdcp.h` and relies on HDCP protocol constants/macros, `ARRAY_SIZE`, DP service IRQ address constants, and the DDC function table supplied through `mod_hdcp_config`.

## Integration Points
Execution code uses this file to populate `hdcp->auth.msg.hdcp1` and `hdcp->auth.msg.hdcp2`. The locality combo read integrates with firmware-capable atomic AUX/I2C callbacks. CPIRQ clearing integrates with DP interrupt handling.

## Risks
Address tables and message sizes are protocol-critical. DP chunking and HDMI offset prefixing must preserve exact framing. `mod_hdcp_read_rx_id_list()` computes DP receiver ID list length from device count; malformed counts or partial reads can affect repeater auth. Atomic locality reads depend on callback semantics and timeout units.

## Test/Build Signals
Build signals include successful resolution of DDC callback types and HDCP message constants. Runtime tests should cover DP and HDMI reads/writes, CPIRQ clear on DP 1.4 and older links, KSV FIFO repeated reads, HDCP 2.x message framing, and locality combo read failures.
