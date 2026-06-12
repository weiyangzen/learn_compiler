# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/chipcommon.h

## Purpose
This header describes the Broadcom chipcommon core register layout and bit definitions needed for chip ID, capabilities, GPIO, clock, PMU, save/restore, and SROM/OTP access.

## Important APIs/Data Structures
`struct chipcregs` maps the chipcommon register block, including chip ID/capabilities, OTP, interrupt, GPIO, watchdog, clock, backplane, ECI, SROM, save/restore, PMU, and SROM/OTP memory areas. `CHIPCREGOFFS(field)` returns a field offset for register access.

Macros define `chipid` fields (`CID_*`), capability bits (`CC_CAP_*`, `CC_CAP2_*`), save/restore control bits, PMU capability fields (`PCAP_*`, `PCAP5_*`, `PCAPEXT_*`), retention control bits, and `PMU_MAX_TRANSITION_DLY`.

## Control Flow
The header has no runtime flow. Callers use the struct offsets and masks with bus accessors to read and write chipcommon registers and interpret capability fields.

## Dependencies
It includes `defs.h` for the `PAD` macro used to create unique padding field names. Callers also require `offsetof` and kernel integer types through their include context.

## Integration Points
PMU code uses `CHIPCREGOFFS(pmustatus)` and `CHIPCREGOFFS(pmu_xtalfreq)`. AI/SI, GPIO, clock, OTP/SROM, and power-management code use the register map and bit masks to configure Broadcom chips.

## Risks
The struct is a hardware register ABI; field order, widths, and offsets must match silicon documentation. Some fields are only valid for certain core revisions, so callers must gate access correctly. Padding macro misuse can produce duplicate field names if `PAD` uniqueness fails.

## Test/Build Signals
Build low-level Broadcom code using chipcommon offsets. Hardware validation should read chip IDs and capabilities, access PMU registers on supported revisions, verify GPIO/clock operations, and confirm offsets match expected register addresses.
