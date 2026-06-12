# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_offset.h

## Purpose
This generated SMUIO 13.0.2 offset header defines register offsets and base indexes for a broad SMUIO register map. It covers the main SMUIO block at base address `0x5a000` and a power-oriented SMUIO block at base address `0x5a800`, leaving field layouts to companion shift/mask headers.

## Important APIs/Data Structures
- Include guard: `_smuio_13_0_2_OFFSET_HEADER`.
- Main block comment: `smuio_smuio_SmuSmuioDec`, base address `0x5a000`, base index `0`.
- Power block comment: `smuio_smuio_pwr_SmuSmuioDec`, base address `0x5a800`, base index `1`.
- SMU and package registers: `regSMUSVI0_TEL_PLANE0`, `regSMUSVI0_PLANE0_CURRENTVID`, and `regSMUIO_MCM_CONFIG`.
- Two CKSVI I2C register banks: `regCKSVII2C_IC_*` from offsets `0x0040` to `0x006d`, and `regCKSVII2C1_IC_*` from offsets `0x0080` to `0x00ad`.
- SMUIO control and ROM registers: reset, halt, power management, GFX misc control, ROM control/status/index/data/start/software-command, and `regROM_SW_DATA_1` through `regROM_SW_DATA_64`.
- GPIO and pinstrap registers: `regSMU_GPIOPAD_*`, `regDFT_PINSTRAPS`, interrupt status/enable/type/polarity, BIF and IO pinstraps, PCC control/select, GPIO interrupt selects, SMIO state and enable registers.
- Power-block registers: `regIP_DISCOVERY_VERSION`, PWROK gap controls, golden TSC increment/count/shadow registers, scratch registers `0` through `7`, display timer controls/debug registers, and `regPWR_IH_CONTROL`.

## Control Flow
There is no executable control flow. Runtime code uses these macros as a static address map: choose a `reg*` macro, use the adjacent `_BASE_IDX` to select the MMIO base, and pass both into register access helpers. Sequential register groups imply common access patterns, such as programming I2C controller state, using `ROM_INDEX`/`ROM_DATA` or ROM software-command registers for ROM transfer, and reading power-block counters or scratch registers.

## Dependencies
- Requires only the preprocessor.
- Depends on AMDGPU register access helpers that understand `reg*` offsets and `_BASE_IDX` bases.
- Requires a compatible SMUIO 13.0.2 shift/mask header for field-level access.
- The numeric constants depend on the generated AMD hardware register specification for SMUIO 13.0.2.

## Integration Points
- Used by ASIC-version-specific AMDGPU code to address SMUIO registers without embedding raw offsets.
- The two I2C banks expose parallel register layouts, which lets shared code address instance 0 or 1 by selecting the matching register macro family.
- ROM register ranges integrate with firmware/BIOS ROM access paths, including indexed access and larger software-command data windows.
- GPIO, pinstrap, PCC, and SMIO offsets support board configuration, interrupt routing, and low-level platform signaling.
- The power block at base index `1` integrates with IP discovery, PWROK sequencing, golden timestamp counter handling, scratch storage, display timer, and interrupt-handler control paths.

## Risks
- The file mixes two base addresses. Any call site that ignores `_BASE_IDX` can read the correct offset from the wrong MMIO aperture.
- Register names use the `reg` prefix rather than the `mm` prefix used in some related headers; consumers need the register-helper convention expected by this generation.
- Large sequential ranges such as `regROM_SW_DATA_1` through `regROM_SW_DATA_64` invite arithmetic assumptions, but the generated macros are the authoritative source.
- Offsets alone cannot protect against field-layout drift; using a shift/mask header from a different SMUIO version can cause incorrect programming.

## Test/Build Signals
- No tests are embedded in the header.
- Build-time coverage checks only that expected macros exist.
- Hardware validation should exercise representative accesses from each major group: I2C controller registers, ROM index/data and software data windows, GPIO interrupt/status registers, and base-index-1 power/TSC/scratch registers.
