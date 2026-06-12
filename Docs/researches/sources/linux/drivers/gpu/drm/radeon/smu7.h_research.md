# Research: sources/linux/drivers/gpu/drm/radeon/smu7.h

## Purpose

`smu7.h` defines shared SMU7 firmware ABI constants and common structures for later Radeon power-management code. It provides global table limits, feature masks, scratch-register bit fields, PID controller layout, firmware-header layout, and display configuration identifiers that are reused by both discrete and fusion SMU7 table headers.

## Important APIs/Data Structures

- Context identifiers distinguish SMC and VBIOS-owned table contexts.
- `SMU7_MAX_LEVELS_*` constants define maximum voltage, graphics, memory, GIO, PCIe link, UVD, VCE, ACP, SAMU, and SMIO table sizes.
- `DPM_NO_LIMIT`, `DPM_NO_UP`, `DPM_GO_DOWN`, and `DPM_GO_UP` encode DPM transition constraints.
- `SCRATCH_B_*` masks encode target and current indices for PCIe, UVD, VCE, ACP, and SAMU states.
- `struct SMU7_PIDController` is the packed PID controller record used by SMU7 DPM tables.
- Feature masks such as `SMU7_SCLK_DPM_CONFIG_MASK`, `SMU7_MCLK_DPM_CONFIG_MASK`, and `SMU7_PCIEGEN_DPM_CONFIG_MASK` select firmware-controlled features; handshake disable masks gate ACP/UVD/VCE clock handshakes.
- `struct SMU7_Firmware_Header` describes firmware image metadata and table offsets; `SMU7_FIRMWARE_HEADER_LOCATION` gives its SRAM/image location.
- `enum DisplayConfig` enumerates display link configurations consumed by firmware policy.

## Control Flow

This shared header has no executable flow. It establishes the common data contracts used when SMU7-specific code builds DPM tables, reads firmware-header offsets, sets feature masks, and interprets scratch registers. Discrete and fusion headers include it and extend the common definitions with ASIC-class-specific table layouts.

## Dependencies

`smu7.h` relies on SMU firmware constants such as `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, and `SMU__NUM_PCIE_DPM_LEVELS` being visible to users. Like the child headers, it uses packed structures to match firmware ABI layout and fixed-width integer types supplied by surrounding kernel headers.

## Integration Points

- `smu7_discrete.h` and `smu7_fusion.h` include this file for limits, PID controller layout, feature masks, and firmware header information.
- DPM code uses the firmware header to locate DPM, fan, CAC, MC, fuse, and global tables in SMU firmware memory.
- Runtime status code can decode scratch register state indices using the `SCRATCH_B_*` fields.
- Feature-enable construction uses the config and handshake masks to decide which firmware services are active.

## Risks

- Duplicate `SMU7_CONTEXT_ID_*` defines in the file are harmless because the values match, but they make future edits easy to misapply.
- Max-level constants are table bounds; mismatch with firmware or caller allocation can overflow packed tables or truncate levels.
- Firmware-header offsets are raw ABI fields, so structure packing and offset interpretation must remain exact.
- Child headers define their own `SMU7_SoftRegisters` type name, so users must avoid including incompatible discrete/fusion layouts in one translation unit in a conflicting way.

## Test/Build Signals

- Compile coverage catches missing SMU count constants and incompatible structure use in SMU7 DPM code.
- Runtime evidence comes from successful firmware-header parsing, table uploads, enabled feature masks, and correct current/target index reporting from scratch registers.
- SMU boot failures, table-offset errors, or disabled DPM features are likely integration signals involving this header.
