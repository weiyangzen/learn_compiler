# Research: sources/linux/drivers/video/fbdev/nvidia/nv_setup.c

## Purpose
`nv_setup.c` performs NVIDIA fbdev hardware discovery and common setup after PCI MMIO has been mapped. It supplies VGA register accessor wrappers, detects RAM and clock limits, probes display connectors, selects CRTC/head state, and fills monitor/panel information used by the main driver.

## Important APIs/Data Structures
Exported functions include `NVCommonSetup()` and VGA/DAC register helpers such as `NVWriteCrtc()`, `NVReadCrtc()`, `NVWriteGr()`, `NVReadGr()`, `NVWriteSeq()`, `NVReadSeq()`, `NVWriteAttr()`, `NVReadAttr()`, `NVWriteMiscOut()`, and DAC read/write helpers. Internal helpers include `NVIsConnected()`, `NVSelectHeadRegisters()`, `nv4GetConfig()`, and `nv10GetConfig()`. Key data structures are `struct nvidia_par`, `struct fb_monspecs`, EDID buffers, and temporary `fb_var_screeninfo`.

## Control Flow
`NVCommonSetup()` initializes register-base pointers into the mapped BAR, derives feature booleans such as `twoHeads`, `fpScaler`, `twoStagePLL`, `WaitVSyncPossible`, and `BlendingPossible`, detects mobile chipsets, reads architecture-specific RAM/clock configuration, selects head 0, unlocks VGA registers, and sets I/O base. It then creates I2C buses, probes EDID through I2C and Open Firmware, determines CRT/DFP/TV and CRTC selection for single- or dual-head cards, applies user-forced display type or CRTC options, records panel dimensions and sync bits for flat panels, transfers chosen monitor specs into `info->monspecs`, and frees temporary EDID/spec allocations.

## Dependencies
The file depends on fbdev EDID parsing, Open Firmware fallback probing, optional I2C bus creation, PCI config access, NVIDIA MMIO/VGA access macros, and the chipset architecture constants in `nv_type.h`.

## Integration Points
`nvidiafb_probe()` calls `NVCommonSetup()` after basic architecture detection and before framebuffer mapping/mode setup. Later code relies on fields set here, including `RamAmountKBytes`, `CrystalFreqKHz`, `MinVClockFreqKHz`, `MaxVClockFreqKHz`, `FlatPanel`, `Television`, `CRTCnumber`, `fpWidth`, `fpHeight`, `fpSyncs`, and selected head register pointers.

## Risks
Connector detection combines EDID, analog-load probing, current hardware state, laptop heuristics, and user overrides; ambiguous hardware can be misclassified. Several paths depend on chipset-specific magic values and direct register writes. Temporary monitor structures are copied by value into `info->monspecs`, so ownership of nested modedb pointers must stay consistent with later cleanup. Optional I2C failure must be tolerated because OF or defaults may be the only remaining source.

## Test/Build Signals
Build signals include successful compilation with and without I2C and across OF-capable configs. Runtime logs report EDID source, analog detection, chosen output type, CRTC number, panel size, and LVDS/TMDS status. Tests should cover single-head CRT, single-head DFP, dual-head A/B connector selection, forced `flatpanel` and `forceCRTC`, mobile fallback, OF EDID fallback, and probe-failure cleanup.
