# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.h

## Purpose
This header defines the public AMBA/AI utility interface and chipcommon constants used by brcmsmac. It provides the `si_pub`/`si_info` bus handle structures, register bit definitions, exported function declarations, and inline metadata accessors.

## Important APIs/Data Structures
`struct si_pub` stores read-only chipcommon revision/capabilities, PMU revision/capabilities, board type/vendor, chip ID/revision, and package. `struct si_info` embeds `si_pub` first and adds bcma and PCI handles plus chip status. Constants describe core size, maximum cores, PCI/PCIe DMA mapping, clock-control status bits, flash/SROM/OTP offsets, dynamic clock frequencies, GPIO priorities, and device path sizes. The declared APIs are `ai_attach()`, `ai_detach()`, `ai_cc_reg()`, clock helpers, device removal detection, and `ai_epa_4313war()`.

## Control Flow
There is no executable flow beyond inline getters that return fields from `struct si_pub`. Implementation control flow lives in `aiutils.c`.

## Dependencies
The header depends on Linux bcma types and brcmsmac local `types.h`. It is coupled to chipcommon and PMU register semantics consumed by hardware initialization code.

## Integration Points
The header is included wherever brcmsmac needs chip identity, capabilities, clock control, or bus removal checks. Its first-field embedding convention lets code cast between `struct si_pub *` and `struct si_info *` in the implementation.

## Risks
Changing `si_pub` field names or the first-field layout breaks implementation casts and accessor callers. Constants encode hardware register ABI; incorrect edits can corrupt clocking, GPIO, OTP, or DMA behavior. Inline getters expose fields directly, so structure semantics are part of the internal driver contract.

## Test/Build Signals
Build failures will surface across hardware init, PMU, and PHY users if declarations drift. Runtime validation is indirect through successful device attach, correct debugfs hardware reporting, and stable suspend/resume/clock behavior.
