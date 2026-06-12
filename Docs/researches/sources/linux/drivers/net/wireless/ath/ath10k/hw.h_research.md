# Research: sources/linux/drivers/net/wireless/ath/ath10k/hw.h

## Purpose

This header is the central hardware contract for ath10k. It declares bus and hardware revisions, firmware and board file names, firmware information element formats, register/value/Copy Engine data structures, hardware parameter fields, hardware operation callbacks, target resource constants, register address macros, and helper prototypes used by the ath10k core, bus, HTT, WMI, BMI, and diagnostic paths.

## Important APIs/Data Structures

- Hardware identity is represented by `enum ath10k_bus`, `enum ath10k_hw_rev`, QCA/WCN device id and chip revision macros, firmware directory macros, and revision test macros such as `QCA_REV_988X` and `QCA_REV_WCN3990`.
- Firmware/board parsing contracts include `struct ath10k_fw_ie`, `enum ath10k_fw_ie_type`, `enum ath10k_fw_wmi_op_version`, `enum ath10k_fw_htt_op_version`, `enum ath10k_bd_ie_type`, and `enum ath10k_bd_ie_board_type`.
- Register and CE abstractions include `struct ath10k_hw_regs`, `struct ath10k_hw_values`, `struct ath10k_hw_ce_regs_addr_map`, `struct ath10k_hw_ce_ctrl1`, `struct ath10k_hw_ce_cmd_halt`, `struct ath10k_hw_ce_host_ie`, `struct ath10k_hw_ce_host_wm_regs`, `struct ath10k_hw_ce_misc_regs`, `struct ath10k_hw_ce_dst_src_wm_regs`, `struct ath10k_hw_ce_ctrl1_upd`, and `struct ath10k_hw_ce_regs`.
- `struct ath10k_hw_params` is the broad per-target capability and policy structure, covering firmware paths, LED/UART pins, descriptor ops, TX/RX modes, channel counter behavior, chain masks, calibration lengths, peer/resource counts, 64-bit addressing, ring fill levels, boot/download quirks, statistics support, SAR, restart behavior, and multicast registration support.
- `struct ath10k_hw_ops` provides optional callbacks for coverage class, PLL clock enable, TX data RSSI padding, and TX data RSSI enablement.
- Inline helpers `ath10k_tx_data_rssi_get_pad_bytes` and `ath10k_is_rssi_enable` call optional hardware ops safely.

## Control Flow

- This header does not implement runtime flow itself, but it shapes initialization order: chip/bus detection chooses hardware ids, hardware tables populate `ar->regs`, `ar->hw_values`, and `ar->hw_params`, then later code expands register macros through the active `ar` pointer.
- Firmware loading code uses the API min/max macros, file-name macros, firmware IE enums, and board IE enums to select and parse firmware/board assets.
- HTT code uses `enum ath10k_hw_txrx_mode`, descriptor ops pointers, target resource macros, 64-bit target flags, and RSSI helper inlines to format TX/RX descriptors and completions.
- HIF/CE code uses `CE_COUNT`, MSI assignment macros, CE register structures, and register address macros to initialize rings and interrupts.
- Hardware helpers declared here, such as `ath10k_hw_fill_survey_time` and `ath10k_hw_diag_fast_download`, are implemented in `hw.c` and called by runtime code after parameters have been selected.

## Dependencies

- The header includes `targaddrs.h` and forward declares HTT descriptor/response structures to avoid requiring full HTT definitions.
- It depends on Linux fixed-width integer types, bit macros, and kernel structures included by users such as `struct ath10k`, `struct survey_info`, and firmware-related code.
- Many macros are contextual and require a local variable named `ar`; for example `RTC_SOC_BASE_ADDRESS`, `CE_COUNT`, and `PCIE_INTR_CLR_ADDRESS` expand through fields of the active ath10k instance.

## Integration Points

- `hw.c` provides the concrete extern tables and hardware ops declared here.
- Core/probe code uses hardware ids, firmware paths, and `struct ath10k_hw_params` to describe a supported device.
- PCI/AHB/SDIO/USB/SNOC bus code consumes bus ids, register addresses, MSI/CE macros, and mailbox definitions.
- HTT RX/TX code consumes TXRX mode enums, descriptor ops, target resource constants, 64-bit flags, and RSSI helper wrappers.
- WMI target configuration uses target resource macros for main, 10.x, TLV, HL, QCA9377 HL, and 10.4 firmware families.
- LED code reads `hw_params.led_pin`, while RFKill and GPIO paths use hardware values and register macros defined here.

## Risks

- Contextual macros that depend on an `ar` symbol are easy to misuse in generic helpers or scopes with a different pointer name.
- Device ids overlap in some cases, so correct bus, chip revision, and hardware revision interpretation is required outside this header.
- Target resource constants are firmware-contract values. Changing peers, TIDs, MSDU descriptors, or WDS limits without matching firmware expectations can break WMI/HTT setup.
- `struct ath10k_hw_params` is a high-impact compatibility surface; adding fields or changing semantics requires auditing all chip table initializers.
- The `MISSING` macro aliases unsupported register fields to zero. Code must know whether a register is valid before using the compatibility aliases.
- Register and bitfield macros mix absolute constants with `ar->regs` indirections; using the wrong hardware table silently points code at wrong addresses.

## Test/Build Signals

- Build signal: all users must compile with the contextual macros and extern declarations, and `hw.c` must define each declared table and operation set.
- Probe signal: devices should resolve to the expected firmware directory, board file format, register table, hardware values, and capability flags.
- Firmware signal: API 2 through API 6 names and IE enums should parse firmware images and select WMI/HTT operation versions consistently.
- Runtime signal: CE setup, MSI assignment, GPIO/LED/RFKill, survey counters, diagnostic download, and HTT descriptor paths should all use the selected hardware parameters without invalid register warnings.
