# Research: sources/linux/include/linux/soc/pxa/mfp.h

## Purpose
Defines PXA/MMP Multi-Function Pin configuration encoding, pin IDs, address-map helpers, and optional runtime configuration APIs.

## Important APIs/Data Structures
The enum lists GPIO and special-function MFP pins. `mfp_cfg_t` encodes pin number, alternate function, drive strength, low-power state, edge detection, and pull state. Macros such as `MFP_CFG()`, `MFP_CFG_DRV()`, `MFP_CFG_LPM()`, and `MFP_CFG_X()` build configurations. `struct mfp_addr_map` maps pin ranges to MFPR offsets. APIs include `mfp_init_base()`, `mfp_init_addr()`, `mfp_read()`, `mfp_write()`, `mfp_config()`, `mfp_config_run()`, and `mfp_config_lpm()` when PXA3xx or MMP support is enabled.

## Control Flow
Board or pinctrl code initializes MFPR base/address maps, builds arrays of encoded settings, configures run-time pins, and switches to low-power settings for suspend/resume.

## Dependencies
Depends on MMIO annotations and PXA/MMP config symbols. The encoding is coupled to MFPR register layout.

## Integration Points
PXA/MMP board files, pinmux setup, suspend/resume, and peripheral drivers use these constants to select pin functions and electrical characteristics.

## Risks
Wrong pin IDs or alternate functions break board I/O. Low-power settings affect suspend current and wake behavior. Address maps must match the exact SoC variant.

## Test/Build Signals
Build signals include PXA3xx/MMP builds and MFP config arrays. Runtime signals include peripherals on expected pins, correct pull/drive behavior, and suspend/resume restoring run-mode settings.
