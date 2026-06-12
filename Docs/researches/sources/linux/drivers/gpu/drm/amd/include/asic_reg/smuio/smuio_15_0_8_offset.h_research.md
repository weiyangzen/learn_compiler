# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_offset.h

## Purpose

This generated header defines SMUIO 15.0.8 register offsets and base-index selectors for AMDGPU register access. It is an addressing map, not a field-layout file; companion shift/mask headers are needed to interpret register contents.

The register map is broad: it covers TSC/timekeeping, software display timers, miscellaneous package/scratch state, two CKSVII2C controller instances, ROM access, GPIO pad control, GPIO interrupt routing/status, and SMIO control.

## Important APIs/Data Structures

The public API consists of `regNAME` offset macros and `regNAME_BASE_IDX` macros.

Important register groups include:

- TSC block at base address `0x5a8a0`: power-good reference-clock gap, golden TSC increment/count, SOC golden TSC shadow, and SOC gap power-good registers.
- Software timer block at base address `0x5aca8`: virtual reset request, display timer 1 and 2 control/debug registers, global display timer control, and `PWR_IH_CONTROL`.
- Misc block at base address `0x5a000`: `SMUIO_MCM_CONFIG`, `IP_DISCOVERY_VERSION`, and `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7`.
- I2C block at base address `0x5a100`: full `CKSVII2C_IC_*` and `CKSVII2C1_IC_*` register windows, including control, target/slave address, SCL timing, interrupts, clear registers, enable/status, FIFO level, SDA timing, DMA thresholds, component parameters, component version/type, and `SMUIO_PWRMGT`.
- ROM block at base address `0x5a380`: ROM control/status/index/data/start registers, software ROM command/status/control registers, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.
- GPIO block at base address `0x5a500`: GPIO pad state/mask/configuration, pinstraps, interrupt status/ack/enable/type/polarity, GPIO interrupt selection registers, multiprocessor interrupt status registers, SMIO index/value controls, open-drain selection, and SMIO enable.

There are no functions, structs, enums, or variables.

## Control Flow

There is no executable control flow. The declaration order follows hardware address blocks and ascending register windows within each block. Each offset macro is paired with a `_BASE_IDX` macro.

Consumer code supplies the real control flow by selecting a register, using the base index to route the access, and applying matching shift/mask macros from a compatible SMUIO version to interpret or update fields.

## Dependencies

This header is self-contained aside from the include guard `_smuio_15_0_8_OFFSET_HEADER`. It depends conceptually on AMDGPU MMIO access helpers that know how to handle base index `0` and `1`, and on matching SMUIO 15.0.8-compatible field definitions for bit-level access.

## Integration Points

The map integrates with SMUIO 15.0.8 AMDGPU code for timekeeping, display timer interrupts, virtual reset, scratch/discovery reads, I2C sideband access, ROM reads or command sequencing, GPIO pad and interrupt programming, and SMIO value selection.

Compared with `smuio_15_0_0_offset.h`, this file adds large I2C, ROM, GPIO, and SMIO register ranges and omits the timer elapsed-control offsets present in 15.0.0. It also shifts scratch-register offsets: scratch registers start at `0x01c9` here rather than `0x01c6` in the 15.0.0 offset header.

## Risks

- The address map is version-specific; reusing these offsets for 15.0.0 would misaddress several registers, including scratch registers and timer registers after `PWR_DISP_TIMER_DEBUG`.
- The software timer block lacks `PWR_DISP_TIMER_ELAPSED_CONTROL` and `PWR_DISP_TIMER2_ELAPSED_CONTROL`, so shared timer code must branch by SMUIO version or feature availability.
- I2C clear registers, ROM command/data registers, and GPIO interrupt acknowledgement registers likely have side effects, but the offset header does not document access rules.
- Many contiguous register windows, especially `ROM_SW_DATA_1` through `ROM_SW_DATA_64`, are vulnerable to off-by-one mistakes in hand-written loops if callers derive offsets manually instead of using the generated macros.
- Base index is not uniform across all logical blocks; consumers must use the provided `_BASE_IDX` per register.

## Test/Build Signals

Build validation comes from compiling SMUIO 15.0.8 code that references these `reg*` and `_BASE_IDX` macros. Runtime signals include successful TSC reads, display timer programming without elapsed-control assumptions, correct scratch/discovery access, functioning CKSVII2C transfers on both controller windows, ROM data access or command completion, and GPIO interrupt routing/status behavior on SMUIO 15.0.8 hardware.
