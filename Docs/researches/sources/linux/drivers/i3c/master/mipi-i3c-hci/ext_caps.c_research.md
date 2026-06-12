# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/ext_caps.c

## Purpose
This file parses MIPI I3C HCI extended capability blocks. It records vendor identity, validates known capability lengths, logs transfer-mode/rate information, stores optional register bases, and applies vendor-specific quirks.

## Important APIs/Data Structures
`CAP_HEADER_LENGTH` and `CAP_HEADER_ID` decode each capability header. `struct hci_ext_caps` maps standard IDs to minimum lengths and parser functions. `struct hci_ext_cap_vendor_specific` maps vendor-specific capability IDs to vendor parsers. The exported API is `i3c_hci_parse_ext_caps()`.

## Control Flow
Parsing starts at `hci->EXTCAPS_regs`, iterates until a zero ID/length or a 0x1000-byte safety limit, validates each capability's length, dispatches vendor-specific IDs 0xc0-0xcf through the vendor table, and dispatches standard IDs through `ext_capabilities`. Hardware ID parsing stores vendor IDs and sets `HCI_QUIRK_RAW_CCC` for NXP. Auto-command and debug parsers store register base pointers in `hci`.

## Dependencies
The parser depends on MMIO reads, Linux bitfield helpers, `hci.h`, `ext_caps.h`, and `xfer_mode_rate.h`.

## Integration Points
`core.c` calls `i3c_hci_parse_ext_caps()` during initialization before command format selection and transport reset. Vendor quirks affect command preparation in `core.c` and `cmd_v2.c`. Auto-command/debug register bases are retained for later feature use.

## Risks
Unknown capabilities are ignored, so future features may be silently unused. The NXP vendor parser writes a reset magic value to vendor space, which is hardware-specific. Transfer mode/rate tables are logged but not used for dynamic mode selection. The parser uses a fixed 0x1000 iteration guard rather than a host-provided region size.

## Test/Build Signals
Build coverage comes from compiling the HCI core with extended capabilities. Runtime signals include debug logs for capability IDs, vendor IDs, transfer rates, and parser errors for undersized or too-large capability blocks.
