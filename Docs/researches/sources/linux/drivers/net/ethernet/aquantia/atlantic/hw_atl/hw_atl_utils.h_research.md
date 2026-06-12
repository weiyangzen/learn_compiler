# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils.h

## Purpose

`hw_atl_utils.h` defines the public data structures, enums, constants, and function prototypes for the Atlantic hardware utility layer. It describes hardware descriptor formats, firmware mailbox layouts, firmware RPC payloads, wake/offload/settings messages, RX filter request structures, firmware state/rate/capability bits, and utility entry points implemented by `hw_atl_utils.c` or firmware-version-specific utility files.

This header is the shared contract between the Atlantic driver core, firmware utility implementations, and chip-specific hardware code.

## Important APIs/Data Structures

Hardware descriptor structures:

- `hw_atl_txd_s` and `hw_atl_txc_s` describe TX data and context descriptors.
- `hw_atl_rxd_s`, `hw_atl_rxd_wb_s`, and `hw_atl_rxd_hwts_wb_s` describe RX descriptors, RX writeback, and timestamp writeback.

Mailbox and stats structures:

- `hw_atl_stats_s` is the firmware mailbox statistics layout.
- `hw_atl_utils_mbox_header` carries mailbox version, transaction id, and error.
- `hw_atl_ptp_offset`, `hw_atl_cable_diag`, and `hw_atl_info` carry firmware-reported PHY, cable, PTP, capability, GPIO, AER, SNR, settings, and diagnostic data.
- `hw_atl_utils_mbox` combines header, stats, and info.

Firmware RPC and offload structures:

- FW 1.x WOL payloads: `drv_msg_enable_wakeup`, `magic_packet_pattern_s`, `drv_msg_wol_add`, and `drv_msg_wol_remove`.
- FW 2.x offload payloads: `offload_ip_info`, `offload_port_info`, `offload_ka_info`, `offload_rr_info`, and `offload_info`.
- `hw_atl_utils_fw_rpc` wraps a `msg_id` and a union of FW 1.x and FW 2.x request bodies.
- `hw_fw_request_iface` and related PTP request structures model firmware requests for PTP GPIO, frequency adjust, and clock adjust.

Configuration and filter structures:

- `hw_atl_utils_settings` contains firmware settings such as MTU, pause/PFC thresholds, EEE timers, wake timer, thermal limits, MSM options, and media mode.
- `smbus_request`, MacSec request/response structures, `aq_rx_filter_vlan`, `aq_rx_filter_l2`, and `aq_rx_filter_l3l4` define mailbox or register-backed configuration payloads.

Enums and constants:

- `gpio_pin_function`, `hal_atl_utils_fw_state_e`, `hw_atl_fw2x_rate`, `hw_atl_fw2x_caps_lo`, `hw_atl_fw2x_caps_hi`, `hw_atl_fw2x_ctrl`, `hw_atl_caps_ex`, L3/L4 protocol and control-bit enums, RX actions, WOL message IDs, and rate masks.
- `HW_ATL_FLUSH()` macro performs a dummy register read through `self`.
- `HW_ATL_GET_REG_LOCATION_FL3L4()` maps filter locations to register indices.

Utility prototypes include firmware init/reset, mailbox/stat reads, MPI link state, permanent MAC retrieval, register dump, power/deinit, stats update, firmware memory transfers, RPC call/wait, WOL setup, version matching, and extern declarations for `aq_fw_1x_ops` and `aq_fw_2x_ops`.

## Control Flow

This file has no executable control flow beyond macro expansion. Its compile-time structure is:

1. Include guard.
2. Descriptor, mailbox, firmware request, settings, filter, state, rate, capability, and control declarations.
3. Forward declarations for core Atlantic structs.
4. Utility function prototypes and firmware ops externs.

At runtime, the packed structures define the binary layout exchanged with hardware descriptors and firmware mailbox/RPC memory. The enums and bit constants are consumed by utility implementations to build control words, parse capabilities, and map firmware state.

## Dependencies

The header assumes Linux kernel types and macros are available through included context, including `u8`, `u16`, `u32`, `u64`, `__le16`, `bool`, `BIT`, `ETH_ALEN`, and `__packed`. It forward-declares `struct aq_hw_s`, `struct aq_fw_ops`, `struct aq_hw_caps_s`, and `struct aq_hw_link_status_s` rather than including their full definitions.

Implementations and consumers depend on `hw_atl_utils.c`, FW 2.x utility code, LLH register helpers, and the broader Atlantic driver model for `struct aq_hw_s`, firmware ops, NIC configuration, and stats.

## Integration Points

This header is included by the Atlantic utility implementation and by driver modules that need hardware descriptor layouts, firmware mailbox formats, filter payload structures, or utility entry points. It is the main shared ABI inside the Atlantic driver for:

- Ring descriptor programming and writeback interpretation.
- Firmware mailbox statistics and diagnostic data.
- Firmware RPC payload construction for WOL, offloads, PTP, SMBus, MacSec, and settings.
- RX filter configuration across VLAN, L2, and L3/L4 domains.
- Firmware state transitions, link-rate mapping, capability parsing, and control flags.
- Firmware ops tables for FW 1.x and FW 2.x paths.

## Risks

- Packed structure layout must exactly match hardware and firmware expectations. Field reordering, type changes, or alignment changes can break descriptor or mailbox interpretation.
- Some structures contain reserved areas that preserve binary offsets; removing or reusing them without firmware contract changes is risky.
- Endianness is explicit only in selected fields such as RX VLAN writeback. Other fields depend on the hardware/firmware protocol and CPU access helpers.
- `HW_ATL_FLUSH()` depends on a local variable named `self`, which makes it context-sensitive and easy to misuse outside expected functions.
- Capability and control enums encode bit positions, not arbitrary enum values. Treating them as sequential values instead of `BIT(enum_value)` inputs can be wrong depending on call site.
- The header declares functions implemented across multiple files, so partial builds or refactors can leave unresolved symbols only at link time.

## Test/Build Signals

Compilation checks that packed structures and prototypes are visible to all consumers and that firmware ops declarations link with implementations. Descriptor and mailbox structures should be covered by full driver builds for all supported architectures, with attention to packed-layout warnings.

Runtime signals include valid TX/RX ring operation, correct RX writeback parsing, successful mailbox reads, firmware RPC calls, WOL/offload/PTP/settings requests, RX filter programming, capability parsing, link-rate mapping, and stats reporting. ABI-sensitive changes should be validated against hardware or firmware tests that compare expected descriptor/mailbox sizes and offsets.
