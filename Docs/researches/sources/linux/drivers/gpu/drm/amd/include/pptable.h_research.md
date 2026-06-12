# Research: sources/linux/drivers/gpu/drm/amd/include/pptable.h

## Purpose

`pptable.h` describes legacy AMD ATOM PowerPlay table layouts used by AMDGPU power-management code. It defines packed firmware/VBIOS data structures, offsets, flexible arrays, and bit flags for parsing power states, clock levels, voltage dependencies, fan tables, thermal policies, media clock limits, PowerTune values, PPM data, and VQ budgeting records.

The file is a binary ABI contract rather than executable logic. Its struct layout must match the on-ROM or firmware-provided table layout byte-for-byte.

## Important APIs and Data Structures

The file starts with `#pragma pack(1)` and ends with `#pragma pack()`, so all declared table structures are byte-packed.

Core table structures include:

- `ATOM_PPLIB_THERMALCONTROLLER`, plus `ATOM_PP_THERMALCONTROLLER_*` and fan parameter macros.
- `ATOM_PPLIB_STATE`, a variable-length legacy state with `ucNonClockStateIndex` and flexible `ucClockStateIndices[]`.
- `ATOM_PPLIB_FANTABLE` through `ATOM_PPLIB_FANTABLE5`, progressively extending fan curve, PWM, RPM, sensitivity, and current fields.
- `ATOM_PPLIB_EXTENDEDHEADER`, which carries offsets to VCE, UVD, SAMU, PPM, ACP, PowerTune, SCLK/VDDGFX, and VQ budgeting tables.
- `ATOM_PPLIB_POWERPLAYTABLE` through `ATOM_PPLIB_POWERPLAYTABLE5`, progressively adding custom thermal policy offsets, fan and extended-header offsets, dependency table offsets, golden identifiers, TDP and leakage information, and load-line data.
- `ATOM_PPLIB_NONCLOCK_INFO`, with classification, thermal bounds, caps/settings, required power, VCLK, and DCLK.
- ASIC-specific clock records such as `ATOM_PPLIB_R600_CLOCK_INFO`, `ATOM_PPLIB_RS780_CLOCK_INFO`, `ATOM_PPLIB_EVERGREEN_CLOCK_INFO`, `ATOM_PPLIB_SI_CLOCK_INFO`, `ATOM_PPLIB_CI_CLOCK_INFO`, `ATOM_PPLIB_SUMO_CLOCK_INFO`, `ATOM_PPLIB_KV_CLOCK_INFO`, and `ATOM_PPLIB_CZ_CLOCK_INFO`.
- Version-two array wrappers: `StateArray`, `ClockInfoArray`, and `NonClockInfoArray`.
- Dependency and limit tables for clock/voltage, CAC leakage, phase shedding, VCE, UVD, SAMU, ACP, PowerTune, PPM, and VQ budgeting.

Macro families define platform capabilities, state classification bits, non-clock capability/settings bits, PCIe link speed/width extraction masks, R600 clock flags, RS780 voltage and side-port memory enums, PPM design constants, and VQ display configuration constants.

## Control Flow

This header has no functions. The implied parser flow is table-driven:

1. Parse an `ATOM_PPLIB_POWERPLAYTABLE*` variant from a packed binary ATOM BIOS buffer.
2. Use size, revision, count, entry-size, and offset fields to locate state arrays, clock info arrays, non-clock info arrays, boot records, fan tables, and extended headers.
3. Use `ucNumStates`, `ucStateEntrySize`, `ucClockInfoSize`, `ucNonClockSize`, and flexible-array entry counts to walk variable-length records.
4. Interpret classification and capability bits to decide which power states apply to boot, battery, balanced, performance, video, thermal, ULV, and display-related conditions.
5. Use dependency tables to map requested clocks to voltage requirements and power limits.

The important control property is that offsets are relative to the beginning of the parent table, as noted by many field comments.

## Dependencies

The file depends on ATOM BIOS scalar typedefs such as `UCHAR`, `USHORT`, and `ULONG`, plus `ATOM_COMMON_TABLE_HEADER`. Those are not declared in this file and must come from the surrounding ATOM BIOS headers.

Several flexible array members use `__counted_by`, which depends on the compiler/kernel annotation environment. Consumers must also respect the `#pragma pack(1)` layout; adding natural alignment or compiling under incompatible packing assumptions would corrupt parsing.

## Integration Points

This header integrates with AMDGPU's ATOM BIOS and power-management code that reads PowerPlay data from VBIOS. It supplies the ABI needed to configure DPM states, fan curves, voltage dependencies, PCIe limits, media clocks, UVD/VCE/SAMU/ACP limits, PowerTune limits, thermal behavior, and platform power budgeting.

`ATOM_PPLIB_EXTENDEDHEADER` is a key integration node because it links the base PowerPlay table to optional subsidiary tables. `ATOM_PPLIB_POWERPLAYTABLE*` variants are the top-level structures consumers use to select the correct revision-specific interpretation.

## Risks

The highest risk is ABI drift. Any field type, order, packing, or flexible-array interpretation change can make the driver parse firmware bytes incorrectly. Because many fields are offsets and counts, one bad value can cascade into out-of-bounds table walking or nonsensical power limits.

There are multiple versioned structures that extend earlier versions by embedding the previous version as `basicTable`, `basicTable2`, and so on. Callers must check revisions and sizes before treating a table as a later version. Bit masks and shifts also require careful use; mixing classification bits with caps/settings bits would produce valid-looking but incorrect policy decisions.

The header provides declarations only, so it cannot validate firmware trust boundaries by itself. Parser code must range-check offsets, entry counts, and table sizes.

## Test and Build Signals

Build signals include successful compilation with the ATOM BIOS base typedefs, `ATOM_COMMON_TABLE_HEADER`, and `__counted_by` available. Warnings around packed flexible arrays, unknown annotations, or changed struct sizes are important signals because layout is the contract.

Runtime validation should include parsing known-good VBIOS PowerPlay tables across several ASIC generations, checking table offsets and sizes against the containing buffer, comparing decoded clocks/voltages/fan policies against expected firmware data, and exercising DPM, fan control, UVD/VCE clock selection, and PowerTune paths.
