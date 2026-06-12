# Research: sources/linux/drivers/gpu/drm/radeon/rv770_smc.h

## Purpose

`rv770_smc.h` defines the packed data contract between the Radeon driver and the RV770-class SMC firmware. It describes SMC state-table layout, performance-level records, clock and voltage value records, soft-register offsets, and the public SMC control/SRAM API implemented by `rv770_smc.c`.

## Important APIs and Data Structures

The header uses `#pragma pack(push, 1)` around SMC-facing structures, making field order and byte layout part of the firmware ABI.

`RV770_SMC_SCLK_VALUE` stores SCLK register images: SPLL function controls, spread-spectrum registers, and the resulting SCLK value. `RV770_SMC_MCLK_VALUE` stores RV770-style MPLL AD/DQ register images, memory power-management control, DLL control, spread-spectrum fields, and the MCLK value. `RV730_SMC_MCLK_VALUE` stores RV730-style memory PLL function-control images. `RV7XX_SMC_MCLK_VALUE` is a union that lets performance levels carry either MCLK layout.

`RV770_SMC_VOLTAGE_VALUE` carries a voltage `value`, table `index`, and padding byte. `RV770_SMC_HW_PERFORMANCE_LEVEL` is the main per-level firmware record: arbitration and sequence/ACPI index fields, display watermark, PCIe Gen2 flags, backbias/strobe/memory-controller flags, timing values, SCLK and MCLK images, VDDC/MVDD/VDDCI records, reserved bytes, state flags, and padding.

`RV770_SMC_SWSTATE` contains one software-state flags byte plus three hardware performance levels, as defined by `RV770_SMC_PERFORMANCE_LEVELS_PER_SWSTATE`. `RV770_SMC_VOLTAGEMASKTABLE` stores high and low masks for VDDC, MVDD, VDDCI, and a reserved fourth slot. `RV770_SMC_STATETABLE` is the complete firmware state table: thermal/system flags, VDDC index metadata, SMIO voltage tables, voltage masks, initial state, ACPI state, driver state, and ULV state.

Soft-register constants start at `RV770_SMC_SOFT_REGISTERS_START` and define offsets for MCLK change timeout, baby-step timer, backbias and voltage delays, ACPI delay, sequence index, MVDD change time, MCLK switch limit, memory-controller block delay, UVD enabled flag, and Lombok ASIC flag.

The public API covers SMC byte copy, start/reset/clock control, running-state query, message sending, inactive wait, SRAM dword read/write, and firmware loading.

## Control Flow

This header does not execute control flow; it defines the binary records that higher-level DPM code fills and the SMC access functions it calls. The expected data flow is: build `RV770_SMC_STATETABLE` from parsed power-management data, fill each `RV770_SMC_SWSTATE` with up to three `RV770_SMC_HW_PERFORMANCE_LEVEL` entries, copy the packed table to SMC SRAM, update soft registers as needed, then use SMC messages to request firmware-controlled state changes.

The unioned MCLK record supports control-flow branching in implementation code by ASIC family: RV770-family hardware uses `mclk770`, while RV730-family hardware uses `mclk730`.

## Dependencies

The header includes `ppsmc.h` for `PPSMC_Msg` and `PPSMC_Result`. Function prototypes reference `struct radeon_device`, which is expected to be declared by files that include Radeon driver headers before or alongside this header.

The data structures use fixed-width integer types such as `uint8_t`, `uint16_t`, and `uint32_t`, reflecting firmware ABI requirements. `rv770_smc.c` supplies the implementation and uses register definitions from `rv770d.h`.

## Integration Points

`rv770_dpm.h` embeds `RV770_SMC_STATETABLE` in `struct rv7xx_power_info` and uses the SMC clock, voltage, MCLK, SCLK, and software-state types in DPM population prototypes. `rv770_smc.c` implements the declared API and performs the actual SRAM and register operations.

The SMC table address constant `RV770_SMC_TABLE_ADDRESS` anchors where the table is expected in SMC memory. The soft-register offsets are integration points between host code and firmware behavior for transition timing, UVD state, and ASIC-specific flags.

## Risks

The packed layout is an ABI risk. Adding fields, changing types, removing padding, or compiling with incompatible assumptions would corrupt firmware interpretation. The duplicate `MAX_NO_VREG_STEPS` definition also appears in `rv770_dpm.h`; these values must remain consistent because driver voltage tables and SMC voltage tables are related.

The unioned MCLK value requires correct family selection before writing a performance level. Reading or writing the wrong union member would produce a valid C object with invalid firmware semantics. The `seqValue`/`ACIndex` anonymous union has the same risk: its meaning depends on which state type is being populated.

Soft-register offsets are raw numeric ABI values. A wrong offset can silently affect a different firmware variable. The public SRAM APIs expose caller-provided limits, so callers must know the correct SRAM size for the active ASIC and firmware.

## Test and Build Signals

Build signals include successful compilation of all consumers using the packed SMC structures and function prototypes. Any compiler issue around anonymous unions, fixed-width integer types, or `#pragma pack` handling would be significant because the file encodes firmware-facing layout.

Runtime validation should confirm that generated `RV770_SMC_STATETABLE` bytes are accepted by firmware, state transitions work for initial, ACPI, driver, and ULV states, soft-register writes affect the intended transition timings, and SRAM read/write helpers can round-trip known values. Cross-family tests should verify both RV770 and RV730 MCLK union layouts.
