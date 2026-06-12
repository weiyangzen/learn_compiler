# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/hci_quirks.c

## Purpose
This file implements AMD-specific MIPI I3C HCI quirk helpers. It adjusts SCL timing, SDA hold/switch delay, and response-buffer threshold values for platforms identified by core match-data quirks.

## Important APIs/Data Structures
`amd_set_od_pp_timing()` writes `HCI_SCL_I3C_OD_TIMING`, `HCI_SCL_I3C_PP_TIMING`, and updates `HCI_SDA_HOLD_SWITCH_DLY_TIMING`. `amd_set_resp_buf_thld()` clears the response buffer threshold field in `QUEUE_THLD_CTRL`. Constants encode 9 MHz-oriented timing values.

## Control Flow
`core.c` calls `amd_set_od_pp_timing()` during reset/init when `HCI_QUIRK_OD_PP_TIMING` is present, and calls `amd_set_resp_buf_thld()` during bus init when `HCI_QUIRK_RESP_BUF_THLD` is present.

## Dependencies
The file depends on Linux I3C master headers and `hci.h`. It uses `reg_read()`/`reg_write()` and `W0_MASK()` from `hci.h`, so functions require a local `hci` pointer.

## Integration Points
The ACPI match entry for `AMDI5017` in `core.c` enables PIO mode plus these AMD timing and response-threshold quirks. The helpers are declared in `hci.h`.

## Risks
The timing values are fixed constants and may not suit non-targeted AMD revisions. Register offsets are platform-specific, so applying the quirk to the wrong hardware could corrupt unrelated registers. The response threshold change alters interrupt/response behavior and needs PIO path validation.

## Test/Build Signals
Build coverage is through the HCI driver. Runtime signals include AMD-matched probe, successful bus init in forced PIO mode, no response underflow due to threshold behavior, and expected bus timing on hardware measurement or functional transfers.
