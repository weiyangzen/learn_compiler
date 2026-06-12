# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_offset.h

## Purpose
This generated AMDGPU register header defines SMUIO 11.0.0 register offsets and base-index selectors. Compared with the smaller SMUIO 10.0.2 map, it includes a larger base SMUIO block with SVI telemetry, MCM config, two CKSVII2C controller register banks, reset/power-management registers, ROM access/control registers, ROM software data registers, GPIO pad and pinstrap controls, SMIO controls, plus a separate power block containing discovery, golden TSC, virtual reset, scratch, display timer, and interrupt-handler offsets.

## Important APIs/Data Structures
- The file exports only `#define` constants: symbolic `mm...` register offsets and matching `<name>_BASE_IDX` selectors.
- The first address block, `smuio_smuio_SmuSmuioDec` at base `0x5a000`, contains most SMUIO control registers and uses base index `0`.
- CKSVII2C controller banks appear as `mmCKSVII2C_*` and `mmCKSVII2C1_*`, each mapping common DesignWare-style I2C registers such as `IC_CON`, `IC_TAR`, `IC_DATA_CMD`, interrupt status/mask/clear registers, FIFO levels, DMA controls, timing controls, component metadata, and enable/status registers.
- ROM-related offsets include `mmROM_CNTL`, `mmPAGE_MIRROR_CNTL`, `mmROM_STATUS`, `mmROM_INDEX`, `mmROM_DATA`, `mmROM_START`, `mmROM_SW_*`, and `mmROM_SW_DATA_1` through `mmROM_SW_DATA_64`.
- GPIO and strap offsets include `mmSMU_GPIOPAD_*`, `mmDFT_PINSTRAPS`, `mmROM_CC_BIF_PINSTRAP`, `mmIO_SMUIO_PINSTRAP`, `mmSMUIO_PCC_*`, and `mmSMUIO_GPIO_INT*_SELECT`.
- The second address block, `smuio_smuio_pwr_SmuSmuioDec` at base `0x5a800`, uses base index `1` for `mmIP_DISCOVERY_VERSION`, `mmSOC_GAP_PWROK`, `mmGFX_GAP_PWROK`, golden TSC registers, `mmPWR_VIRT_RESET_REQ`, scratch registers, display timers, and `mmPWR_IH_CONTROL`.

## Control Flow
This header has no runtime control flow. It provides compile-time address constants that AMDGPU register-access helpers expand when reading or writing SMUIO 11.0.0 registers.

## Dependencies
- The file has no direct `#include` dependencies and is guarded by `_smuio_11_0_0_OFFSET_HEADER`.
- It depends conceptually on the matching SMUIO 11.0.0 shift/mask header for field layout, though this file itself provides only offsets and base indices.
- Runtime register access depends on AMDGPU's ASIC-specific dispatch and register helper layers to choose the correct base index and MMIO aperture.

## Integration Points
- SMUIO version/topology code can use the MCM, discovery, pinstrap, and GPIO-pad offsets to identify hardware configuration and board straps.
- SMU I2C support can use the two CKSVII2C register banks to configure targets, issue data commands, handle interrupts, inspect FIFO levels, and manage controller enable/status state.
- ROM and VBIOS-related paths can use ROM index/data/status/control and software data registers for ROM access or firmware-mediated ROM operations.
- Reset and power-management paths can target `mmSMUIO_MP_RESET_INTR`, `mmSMUIO_SOC_HALT`, `mmSMUIO_PWRMGT`, `mmPWR_VIRT_RESET_REQ`, display timer registers, and `mmPWR_IH_CONTROL`.
- GPIO and SMIO paths can use the pad mask/output/input/pull/open-drain/interrupt-selection registers to manage SMU-visible pins.

## Risks
- SMUIO 11.0.0 reuses register names found in other SMUIO versions but with different offsets and sometimes different base blocks; incorrect ASIC selection can silently access the wrong register.
- The two base indices divide the main SMUIO block from the power block; using a base index from one block with an offset from the other can misroute access.
- CKSVII2C and CKSVII2C1 banks are structurally similar and close together, so bank-selection mistakes may program the wrong controller.
- ROM and GPIO registers can affect boot firmware access or board-level pins; accidental writes can have broader effects than simple status-register reads.
- The header does not provide field masks, access permissions, or sequencing rules, so consumers must pair it with the correct field definitions and hardware-specific programming order.

## Test/Build Signals
- Compile-time signal is successful inclusion and macro resolution for SMUIO 11.0.0 consumers.
- Runtime signal is correct discovery reads, working SMU I2C transactions, valid ROM/GPIO behavior, correct reset/power-management handling, and functioning display timer interrupts on matching ASICs.
- There is no standalone unit-test surface in this offset-only header; validation comes from build coverage and hardware initialization, I2C, ROM, GPIO, and power-management paths that exercise these registers.
