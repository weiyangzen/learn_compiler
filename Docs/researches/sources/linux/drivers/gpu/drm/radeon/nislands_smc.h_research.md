# Research: sources/linux/drivers/gpu/drm/radeon/nislands_smc.h

## Purpose

`nislands_smc.h` defines the packed binary layouts and firmware offsets used to build Northern Islands SMC state tables. It is the ABI between the host Radeon DPM code and the SMC firmware for performance levels, software states, voltage masks, CAC/power tables, memory-controller register tables, memory-arbitration timing tables, and SPLL divider tables.

## Important APIs/Data Structures

- `NISLANDS_MAX_SMC_PERFORMANCE_LEVELS_PER_SWSTATE` caps the number of hardware performance levels in one SMC software state.
- `PP_NIslands_Dpm2PerfLevel` and `PP_NIslands_DPM2Parameters` carry DPM2 throttling and TDP-limit parameters.
- `NISLANDS_SMC_SCLK_VALUE`, `NISLANDS_SMC_MCLK_VALUE`, and `NISLANDS_SMC_VOLTAGE_VALUE` describe firmware-ready clock and voltage programming values.
- `NISLANDS_SMC_HW_PERFORMANCE_LEVEL` combines arbitration, display watermark, PCIe generation, strobe/memory flags, clock values, voltages, power-gating flags, state flags, SQ throttling, and DPM2 fields for one performance level.
- `NISLANDS_SMC_SWSTATE`, `NISLANDS_SMC_SWSTATE_SINGLE`, and `NISLANDS_SMC_STATETABLE` organize initial, ACPI, ULV, and driver-selected states for firmware consumption.
- `PP_NIslands_CACTABLES`, `SMC_NIslands_MCRegisters`, `SMC_NIslands_MCArbDramTimingRegisters`, and `SMC_NISLANDS_SPLL_DIV_TABLE` describe power-estimation, memory-register, DRAM-timing, and SPLL tables.
- `NISLANDS_SMC_FIRMWARE_HEADER_*` offsets map named table pointers inside the SMC firmware header at `NISLANDS_SMC_FIRMWARE_HEADER_LOCATION`.

## Control Flow

The file has no functions. The control flow it supports is data-driven: host DPM code allocates and fills packed structures, writes them into SMC SRAM at addresses discovered from the firmware header, and then sends SMC messages to switch states or enable features. Flexible-array fields like `NISLANDS_SMC_SWSTATE.levels[]` make the state size depend on `levelCount`.

## Dependencies

- The header depends on fixed-width integer types and a compiler supporting `#pragma pack(push, 1)`/`#pragma pack(pop)`.
- It complements `ppsmc.h`, which defines generic SMC flags and messages, and `pptable.h`, which describes the BIOS PowerPlay source data from which many of these SMC tables are derived.
- Consumers rely on NI SMC SRAM access helpers and SMC message helpers implemented outside this header.

## Integration Points

- Northern Islands DPM code uses these structures when translating ATOM PowerPlay tables and runtime policy into firmware state tables.
- Clock setup integrates through the SCLK, MCLK, and SPLL divider layouts, which mirror PLL register programming sequences.
- Voltage and regulator control integrate through `NISLANDS_SMC_VOLTAGEMASKTABLE`, high/low SMIO masks, VDDC/MVDD/VDDCI values, and soft-register offsets.
- Memory timing and arbitration updates integrate through `SMC_NIslands_MCRegisters` and `SMC_NIslands_MCArbDramTimingRegisters`.

## Risks

- Structure packing is part of the firmware ABI. Padding, alignment, field order, or width changes would corrupt firmware interpretation.
- Some structures contain flexible or variable-sized trailing arrays; callers must size allocations and copies from counts rather than `sizeof` alone.
- The constants encode table capacities such as 16 performance levels, 32 MC register slots, and 20 register sets. Overflowing those limits would write invalid firmware data.
- Endianness and unit conversion are left to consumers; the file only describes field layout.

## Test/Build Signals

- Build signal: DPM source files that include this header must compile with packed structures and typedef names visible.
- Runtime signal: successful SMC firmware loading, table upload, DPM enablement, state switching, and stable clock/voltage transitions validate the layouts.
- Failure signal: SMC message failures, bad clocks, memory-training issues, fan/CAC misbehavior, or hangs during DPM transitions are likely symptoms of malformed tables or wrong firmware-header offsets.
