# Research: sources/linux/drivers/gpu/drm/radeon/pptable.h

## Purpose

`pptable.h` describes the packed ATOM BIOS PowerPlay table formats consumed by Radeon power-management code. It defines table revisions, thermal-controller descriptors, fan tables, state arrays, non-clock info, clock-info records for multiple ASIC families, dependency tables, leakage and phase-shedding tables, media-engine clock tables, PowerTune tables, and PPM tables.

## Important APIs/Data Structures

- `ATOM_PPLIB_THERMALCONTROLLER` and `ATOM_PP_THERMALCONTROLLER_*` constants describe the thermal and fan-controller source reported by the BIOS.
- `ATOM_PPLIB_POWERPLAYTABLE` through `ATOM_PPLIB_POWERPLAYTABLE5` represent progressive PowerPlay table revisions with offsets to state, clock, non-clock, fan, extended, voltage-dependency, CAC, and TDP data.
- `ATOM_PPLIB_FANTABLE`, `ATOM_PPLIB_FANTABLE2`, and `ATOM_PPLIB_FANTABLE3` describe temperature-to-PWM fan policy.
- Platform, classification, and capability flags describe PowerPlay support, AC/DC constraints, ASPM, voltage control, BACO, regulator-hot handling, UI state class, UVD/video support, PCIe speed/width, limited refresh, VariBright, DRR, and memory DLL policy.
- `ATOM_PPLIB_NONCLOCK_INFO`, `StateArray`, `ClockInfoArray`, and `NonClockInfoArray` are the indexed state metadata containers.
- Family-specific clock records include `ATOM_PPLIB_R600_CLOCK_INFO`, `ATOM_PPLIB_RS780_CLOCK_INFO`, `ATOM_PPLIB_EVERGREEN_CLOCK_INFO`, `ATOM_PPLIB_SI_CLOCK_INFO`, `ATOM_PPLIB_CI_CLOCK_INFO`, and `ATOM_PPLIB_SUMO_CLOCK_INFO`.
- Dependency and auxiliary tables include clock-voltage dependency/limit records, CAC leakage, phase shedding, VCE/UVD/SAMU/ACP limits, PowerTune, and PPM records.

## Control Flow

The header has no functions. Its tables drive parser control flow in consumers: code reads `ucDataRevision`, entry sizes, counts, and offset fields; casts the relevant subtable; iterates variable-length arrays; then translates BIOS power states into driver and SMC DPM state objects. Later revisions add offsets and capabilities without replacing the base table.

## Dependencies

- The file depends on ATOM BIOS primitive types and `ATOM_COMMON_TABLE_HEADER`, usually provided by Radeon ATOM headers.
- It uses packed layout pragmas and flexible or variable-length arrays, so consumers must preserve binary layout exactly.
- It feeds Radeon PM and DPM code, and indirectly feeds SMC table headers such as `nislands_smc.h`.

## Integration Points

- BIOS parsing code maps ATOM PowerPlay tables into `struct radeon_power_state`, clock/voltage dependency tables, fan control policy, thermal-controller setup, media-engine clocks, and PowerTune limits.
- DPM code uses table capabilities to decide whether it may control PCIe lanes, voltages, VDDCI/MVDD, UVD/VCE states, dynamic refresh, or thermal/power limits.
- SMC state-table builders use clock, voltage, non-clock, and capability data from these structures as input to firmware-specific table formats.

## Risks

- Most offsets are BIOS-relative and many arrays are variable-sized; incorrect offset bounds checks or entry-size assumptions can parse outside the table.
- Structure layout is firmware/BIOS ABI. Changing packing, field order, or type widths would break real BIOS data.
- Multiple revisions share prefix structures but add fields; consumers must check table size and revision before reading newer offsets.
- Some arrays are represented with one-element trailing arrays or flexible arrays. Callers must allocate or validate based on `ucNumEntries`, not static `sizeof`.

## Test/Build Signals

- Build signal: consumers must compile with the ATOM type definitions visible and without packed-layout warnings that change ABI.
- Runtime signal: correct detection of thermal controllers, fan curves, power states, clock dependencies, UVD/VCE clocks, and PowerTune limits indicates successful table parsing.
- Failure signal: missing power profiles, bad voltage selection, fan misconfiguration, DPM disablement, or out-of-range BIOS-table reads are the primary risks to test around.
