# Research: sources/linux/drivers/gpu/drm/radeon/rv6xxd.h

## Purpose
This header provides RV6xx register offsets and bitfield macros for power management, memory timing, thermal throttling, display-gap control, voltage GPIO selection, and PCIe link-management programming.

## Important APIs/Data Structures
There are no functions or C structs. The important interface is the set of register macros: `GENERAL_PWRMGT`, `MCLK_PWRMGT_CNTL`, `MPLL_FREQ_LEVEL_0`, `VID_RT`, `TARGET_AND_CURRENT_PROFILE_INDEX`, `VID_UPPER_GPIO_CNTL`, `CG_DISPLAY_GAP_CNTL`, `CG_THERMAL_CTRL`, spread-spectrum registers, memory-controller timing/refresh registers, LVTM synchronization registers, and PCIe indirect registers such as `PCIE_LC_CNTL` and `PCIE_LC_SPEED_CNTL`.

## Control Flow
The header has no control flow. Its macros are consumed by C code that reads, masks, and writes MMIO or PCIe-indirect registers. Bitfield helpers encode values by shifting into the correct hardware positions, and masks are used with `WREG32_P`-style read/modify/write calls.

## Dependencies
The header is standalone apart from normal C preprocessing. It is included by RV6xx DPM implementation code that supplies register access macros and device context.

## Integration Points
`rv6xx_dpm.c` uses these definitions for clock stepping entries, voltage/backbias programming, thermal-event source selection, display-gap programming, current profile reads, and PCIe ASPM/Gen2 handling. Shared R600 helpers may also expect compatible register semantics when called by the RV6xx implementation.

## Risks
Incorrect bit masks or shifts here directly corrupt hardware programming. Several macro names overlap with other Radeon family headers, so including multiple family register headers in the same translation unit could create conflicts. Register semantics are tightly tied to RV6xx hardware; reuse for RV7xx or later chips would be unsafe unless fields are known to match.

## Test/Build Signals
Compilation catches missing macro names but not wrong bit encodings. Runtime signals include DPM state transitions completing, current profile index reads matching expected levels, PCIe Gen2/ASPM settings taking effect, thermal throttling behavior, and absence of hangs during memory-clock changes.
