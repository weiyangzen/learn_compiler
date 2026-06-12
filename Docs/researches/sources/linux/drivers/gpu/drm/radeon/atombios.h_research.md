# Research: sources/linux/drivers/gpu/drm/radeon/atombios.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8d1ef797ba0a_0001: lines 1-5116
- chunk_1ccee0e088a5_0002: lines 5117-7980

## Synthesized Findings

### chunk_8d1ef797ba0a_0001 lines 1-5116

# Chunk Research: chunk_8d1ef797ba0a_0001

Source path: `sources/linux/drivers/gpu/drm/radeon/atombios.h`  
Line range: 1-5116

## Scope

This chunk is the first 5,116 lines of the packed ATOM BIOS ABI header used by the radeon DRM driver. It defines ROM/table envelopes, command-table parameter blocks, data-table layouts, device/object metadata, voltage/power metadata, and integrated-system-info layouts through the beginning of the Trinity `ATOM_INTEGRATED_SYSTEM_INFO_V1_7` description. It is declarative C header content, not executable logic.

## APIs And ABI Surface

- Header contract and packing:
  - Defines `_ATOMBIOS_H`, `ATOM_VERSION_MAJOR`, `ATOM_VERSION_MINOR`, and `ATOM_HEADER_VERSION`.
  - Requires `ATOM_BIG_ENDIAN` to be defined before inclusion and uses endian-specific bitfield layouts throughout.
  - Opens `#pragma pack(1)` at line 184, so all BIOS-facing tables are byte-aligned ABI structs. This remains active through this chunk.
  - Under `_H2INC`, supplies basic `ULONG`, `UCHAR`, and `USHORT` typedefs for non-kernel/header-conversion consumers.

- ROM and master table roots:
  - `ATOM_COMMON_TABLE_HEADER` is the common prefix for BIOS data and command tables.
  - `ATOM_ROM_HEADER` records the ATOM signature, runtime/PM/PCI offsets, and the master command/data table offsets.
  - `ATOM_MASTER_LIST_OF_COMMAND_TABLES` and `ATOM_MASTER_COMMAND_TABLE` expose command table offsets for ASIC init, clock programming, display/encoder/transmitter control, I2C/AUX, voltage, DP service, and other BIOS parser calls.
  - Backward-compatible command aliases map old names onto newer table slots, for example `ReadEDIDFromHWAssistedI2C -> ProcessI2cChannelTransaction`, `UNIPHYTransmitterControl -> DIG1TransmitterControl`, and legacy TMDS/LVDS/LCD/TV names onto reused command entries.

- Command parameter APIs:
  - Clock and PLL APIs include `COMPUTE_MEMORY_ENGINE_PLL_PARAMETERS` through `_V5`, `COMPUTE_GPU_CLOCK_*_V1_6`, `COMPUTE_MEMORY_CLOCK_PARAM_PARAMETERS_V2_1`, `SET_ENGINE_CLOCK_PARAMETERS`, `SET_MEMORY_CLOCK_PARAMETERS`, and `ASIC_INIT_PARAMETERS`.
  - Display power and gating APIs include `DYNAMIC_CLOCK_GATING_PARAMETERS`, `ENABLE_DISP_POWER_GATING_PARAMETERS_V2_1`, and `ENABLE_ASIC_STATIC_PWR_MGT_PARAMETERS`.
  - DAC/DIG encoder APIs include `DAC_LOAD_DETECTION_PARAMETERS`, `DAC_ENCODER_CONTROL_PARAMETERS`, `DIG_ENCODER_CONTROL_PARAMETERS` through `_V4`, and panel/DVO/LVDS/TMDS variants.
  - Transmitter APIs include `DIG_TRANSMITTER_CONTROL_PARAMETERS` through `_V4` and `DIG_TRANSMITTER_CONTROL_PARAMETERS_V1_5`, with versioned config bitfields for link selection, coherent mode, ref clock source, HPD, lane count, DP voltage swing/pre-emphasis, and DIG front-end selection.
  - CRTC/display APIs include output-control parameter aliases, blank/enable CRTC parameters, overscan/replication/source selection, pixel-clock parameters through `_V6`, display PLL adjustment, YUV enable, CRTC timing, DTD timing, and VESA-style mode timing records.
  - I2C/DDC/AUX-adjacent command parameter blocks include obsolete EDID read/write helpers, `WRITE_ONE_BYTE_HW_I2C_DATA_PARAMETERS`, setup structures, and power connector detection allocations.
  - Spread spectrum, memory training, voltage, and TV encoder command APIs are defined with versioned parameter and PS-allocation structures.

- Data table APIs:
  - `ATOM_MASTER_LIST_OF_DATA_TABLES` and `ATOM_MASTER_DATA_TABLE` expose offsets for firmware info, LCD info, GPIO/I2C info, VRAM usage, object header, PowerPlay info, integrated system info, voltage object info, power source info, and other BIOS data tables.
  - Firmware info evolves from `ATOM_FIRMWARE_INFO` through `ATOM_FIRMWARE_INFO_V2_2`, with `ATOM_FIRMWARE_INFO_LAST` set to `_V2_2`.
  - Integrated system info versions include the original `ATOM_INTEGRATED_SYSTEM_INFO`, RS780-style `_V2`, RR-style `_V5`, Llano/Ontario `_V6`, `ATOM_FUSION_SYSTEM_INFO_V1`, and the Trinity `_V1_7` struct.
  - Display data tables include LVDS/LCD info (`ATOM_LVDS_INFO`, `_V12`, `ATOM_LCD_INFO_V13`), spread spectrum info, analog TV info, DPCD info, component video info, VRAM usage reservation info, GPIO pin LUT, and object/path tables.
  - Object metadata includes `ATOM_OBJECT_HEADER`, object tables, display paths, external display connection info, record headers, and many record payload types for I2C, HPD, output protection, connector device tags, GPIO control, encoder caps, router mux selection, AUX/DDC/HPD LUTs, object links, and bracket layout.
  - Voltage and power data tables include legacy voltage info, voltage-control/formula objects, V3 voltage object unions for GPIO/I2C/leakage/SVID2, ASIC profiling info, power source info, clock/voltage capabilities, and available SCLK lists.

## Control Flow

There are no functions or branches executed by this header itself. Control flow is encoded as data contracts:

- The driver locates `ATOM_ROM_HEADER` via the fixed ROM header pointer offset, then follows `usMasterCommandTableOffset` and `usMasterDataTableOffset` to table offset lists.
- Command execution is table-driven: the driver selects a command table slot from `ATOM_MASTER_LIST_OF_COMMAND_TABLES`, chooses the parameter struct by table revision/content revision, fills parameter space, and invokes the ATOM interpreter in `atom.c`/radeon ATOM helpers.
- Data lookup is offset-driven: the driver selects a data table slot from `ATOM_MASTER_LIST_OF_DATA_TABLES`, casts the BIOS bytes to the matching versioned struct, and reads bitfields/arrays/flexible records according to table revisions.
- Many parameter blocks are bidirectional. For example PLL compute structs overlay input clock fields and output divider fields in unions; voltage info input structs share command allocations with output structs. Callers must know whether a field is input or output from command/table revision.
- Version fallback is explicit through `_LAST` macros and backward-compatible aliases, but correct runtime use still depends on each table's `ATOM_COMMON_TABLE_HEADER` revision values.

## State And Data Model

- Persistent BIOS state is represented as packed ROM-resident tables and command parameter-space layouts. This header defines byte offsets, IDs, masks, bit shifts, and fixed/flexible array records used to interpret those bytes.
- Device/display state is modeled by bit vectors:
  - DAC, CRTC, DIG, PPLL, scaler, TV standard, power-management, and enable/disable constants near the top of the chunk.
  - `ATOM_DEVICE_*_INDEX` and `ATOM_DEVICE_*_SUPPORT` map CRT/LCD/TV/DFP/CV devices to bit positions.
  - Encoder IDs, encoder enum masks, connector type bits, DAC info bits, and I2C ID bits describe display routing and connector capabilities.
- Clock state is modeled in 10 kHz units almost everywhere, with PLL divider fields, post dividers, fractional dividers, ref clock selectors, and spread-spectrum parameters. Some integrated-system comments switch to MHz, Hz, 10 Hz, ns, or 0.01 us units.
- Display timing state is represented by VESA-like `ATOM_MODE_TIMING`, EDID/DTD-like `ATOM_DTD_FORMAT`, CRTC timing parameter blocks, LVDS/LCD panel timing records, and VRAM-resident EDID/mode table address constants.
- Object topology is modeled by object headers, connector/router/encoder/protection/display-path table offsets, object source/destination lists, and record chains. Several structs use flexible arrays, so `ucRecordSize`, `ucNumberOf*`, and `usSize` fields are part of bounds interpretation.
- Voltage/power state is modeled by voltage source types, command modes, virtual voltage IDs, regulator IDs, GPIO/I2C/SVID2 voltage objects, leakage/EVC/EVV lookup tables, ASIC profiling tables, and power source sensor objects.
- Integrated APU/platform state captures boot clocks, UMA/sideport/NB voltages, HT link and memory timing values, DDI slot configs, backlight/PWM, spread spectrum, SCLK availability, TDP config, and external display connection info.

## Dependencies

- Type dependencies: requires `ULONG`, `USHORT`, and `UCHAR` from the surrounding kernel/radeon include environment unless `_H2INC` supplies them.
- Endianness dependency: `ATOM_BIG_ENDIAN` must be defined by the including context. Bitfields are conditionally reversed; a missing definition is a compile-time error.
- Include path dependency: `sources/linux/drivers/gpu/drm/radeon/atom.h` includes this header, and `radeon_atombios.h`/radeon source files consume these ABI definitions indirectly.
- External semantic dependencies:
  - Many comments refer to object IDs from `objectid.h`; this chunk does not define those object ID numeric values.
  - Command table execution depends on the ATOM parser/interpreter and helper code outside this file.
  - Register names, DPCD bytes, PCI config fields, SBIOS/INT15 callbacks, PowerPlay tables, SMU behavior, and board-specific fuse/regulator semantics are referenced but not implemented here.
- Observed consumers in the same radeon tree include `radeon_atombios.c`, `atombios_encoders.c`, `kv_dpm.c`, and `trinity_dpm.c`, which cast BIOS bytes into types such as `ATOM_OBJECT_HEADER`, `DIG_ENCODER_CONTROL_PARAMETERS_V4`, `ATOM_VOLTAGE_OBJECT_INFO_V3_1`, and `ATOM_INTEGRATED_SYSTEM_INFO_V1_7`.

## Risks And Edge Cases

- ABI packing is fragile. Removing `#pragma pack(1)`, changing field order, or changing bitfield order would break interpretation of ROM bytes.
- Endian bitfields are risky because C bitfield layout is implementation-sensitive; the header mitigates with `ATOM_BIG_ENDIAN` branches but consumers still depend on compiler behavior matching the expected ABI.
- Many fields are overloaded through unions. Misidentifying input vs output use, command revision, or action code can make callers read stale/uninitialized parameter-space bytes.
- Several structs contain flexible arrays or fixed placeholder arrays that are not true bounds, including object tables, display paths, GPIO pin LUTs, fake EDID records, voltage LUTs, and power source objects. Parsers must use table size, record size, entry counts, and offsets rather than `sizeof` alone.
- Comments document obsolete names and misspellings that remain ABI-visible, such as `DYNAMICE_*`, `ASSIGMENT`, `VOTLAGE`, `VOLTTAGE`, and `TRASMITTER`. Cleanup-style renames would break callers or firmware table compatibility.
- Numeric units are inconsistent across tables. Most clocks are 10 kHz, but panel PWM, spread-spectrum rates, memory/FSB/HT comments, VRAM sizes, and timing latency comments use different units.
- Some macros intentionally alias different historical meanings onto the same bit, such as firmware spread-spectrum capability bits changing interpretation between firmware table versions.
- `ATOM_FIRMWARE_INFO_LAST`, `ATOM_LVDS_INFO_LAST`, and similar `_LAST` macros are convenience aliases, not safe runtime version detection. Runtime code must still inspect table header revisions.
- The chunk includes long descriptive comments that mention behavior controlled by SBIOS, DAL, VBIOS, SMU, PowerPlay, and DPCD. Those behavior contracts are not enforceable in this header.

## Unresolved Cross-Chunk References

- This chunk ends at line 5116 inside the descriptive comment for `ATOM_INTEGRATED_SYSTEM_INFO_V1_7`. The second backlight-control mode and later field descriptions continue after this chunk.
- The full file continues with additional ATOM BIOS definitions after line 5116. Later chunks are needed to cover remaining integrated-system fields, newer structures, legacy aliases, final packing restoration, and any closing compatibility macros.
- Several symbols referenced here are defined outside this chunk or outside this header, including object IDs, ATOM interpreter APIs, `ATOMBIOS_VRAM_USAGE_START_ADDR`, PowerPlay table layouts, and register-level semantics.
- The master command/data table lists include slots whose detailed parameter structures are either aliases, obsolete, or defined later/outside this chunk; cross-checking later chunks is needed before claiming whole-file coverage.


### chunk_1ccee0e088a5_0002 lines 5117-7980

# Chunk Research: chunk_1ccee0e088a5_0002

Source path: `sources/linux/drivers/gpu/drm/radeon/atombios.h`
Line range: 5117-7980

## Scope

This chunk is the final large segment of Radeon's legacy ATOM BIOS ABI header. It contains packed C structure declarations, unions, bitfield-compatible accessors, command parameter blocks, BIOS scratch-register masks, VESA/VBE data layouts, DisplayPort/I2C transaction layouts, legacy PowerPlay tables, compatibility aliases, and the closing `#pragma pack()` / include guard. It ends by including `pptable.h` after `_ATOMBIOS_H` closes.

There is almost no executable C logic in this range. The behavioral surface is an ABI: C code, ATOM table interpreters, VBIOS scripts, ACPI VFCT parsing, and BIOS binary data must agree exactly on field order, width, packing, endianness conventions, and revision-specific table selection.

## APIs And Exported Surface

- `ATOM_INTEGRATED_SYSTEM_INFO_V1_8` and `ATOM_FUSION_SYSTEM_INFO_V2` describe Kaveri/Kabini APU integrated system data, including boot clocks, Dentist VCO, UMA clock, display-clock voltage capability, requested display vector, VBIOS/GPU/system capability flags, PWM/backlight parameters, thermal limits, ACP reserved memory, spread-spectrum settings, LVDS timing overrides, NB p-state clocks/voltages, TDP config, available SCLK list, and embedded external display connector info.
- External spread-spectrum and I2C setup data is exposed through `ATOM_I2C_DATA_RECORD`, `ATOM_I2C_DEVICE_SETUP_INFO`, `ATOM_ASIC_MVDD_INFO`, `ATOM_MCLK_SS_INFO`, `ATOM_ASIC_SS_ASSIGNMENT`, `_V2`, `_V3`, and `ATOM_ASIC_INTERNAL_SS_INFO*`.
- BIOS scratch register state is exported as `ATOM_S0_*` through `ATOM_S9_*` bit masks, byte-lane variants, shift constants, and compact set/clear opcodes such as `SET_ATOM_S6_DEVICE_CHANGE`, `CLEAR_ATOM_S6_LID_STATE`, and `SET_ATOM_S7_DOS_8BIT_DAC_EN`.
- Driver helper macros `GetIndexIntoMasterTable`, `GET_COMMAND_TABLE_COMMANDSET_REVISION`, `GET_COMMAND_TABLE_PARAMETER_REVISION`, `GET_DATA_TABLE_MAJOR_REVISION`, and `GET_DATA_TABLE_MINOR_REVISION` provide compile-time or pointer-based access to ATOM master table indexes and table revision fields.
- VBIOS command parameter structs include memory PLL init, GPIO pin control, scaler enable, hardware icon/cursor enable, graphics surface enable variants, memory cleanup, display surface size query, palette data control, interrupt service, indirect I/O access, SW I2C, AUX/I2C transactions, DP encoder service, hardware misc operation, hardware block instance select, DVO encoder control, and DFP DPMS status change.
- Legacy video tables include OEM info, internal TV standard mode pointers, TV mode/scaler lookup structs, standard VESA timing tables, VESA-to-extended-mode mapping, VBE information blocks, flat panel info, and VESA mode info.
- Memory/VRAM ABI definitions include memory vendor blocks, memory setting IDs, MC init register blocks, memory density/vendor IDs, MCuCode header metadata, VRAM module versions V1-V7, memory timing formats V0/V1/V2, VRAM info headers V2/V3/V4/V2_1, VRAM GPIO detection, and memory training info.
- Display output ABI definitions include BIOS function/subfunction constants, transmitter/encoder info tables, display clock source descriptors, `ATOM_DISP_OUT_INFO*`, DP AUX/service tables, DIG transmitter PHY/PLL analog settings, GFX harvesting parameters, memory scratch memory-type masks/strings, DAC/TMDS/xTMDS/connector/supported-device tables, and DVO/encoder attributes.
- Legacy PowerPlay ABI is provided by `ATOM_POWERMODE_INFO` V1/V2/V3, `ATOM_POWERPLAY_INFO` V1/V2/V3, `ATOM_PM_MISCINFO*` policy flags, overdrive interrupt bits, thermal controller IDs, and the fixed `ATOM_MAX_NUMBEROF_POWER_BLOCK` count.
- The ACPI VFCT/GOP BIOS surface is exported as `AMD_ACPI_DESCRIPTION_HEADER`, `UEFI_ACPI_VFCT`, `VFCT_IMAGE_HEADER`, `GOP_VBIOS_CONTENT`, and `GOP_LIB1_CONTENT`.
- The chunk also publishes many compatibility aliases mapping older names to newer table or command names, for example `Object_Info` to `Object_Header`, `DispOutInfo` to `TV_VideoMode`, `DFP1OutputControl` to `TMDSAOutputControl`, and `ATOM_SUPPORTED_DEVICES_INFO_LAST` to `ATOM_SUPPORTED_DEVICES_INFO_2d1`.

## Control Flow

There is no runtime control flow implemented in this chunk. The closest equivalents are data-driven dispatch contracts:

- `GetIndexIntoMasterTable(COMMAND|DATA, FieldName)` computes a master-table index from a struct field offset. Callers use that index with ATOM parser helpers such as `atom_parse_data_header()` or `atom_execute_table*()` outside this file.
- Revisioned structures encode parse-time branching. In-tree consumers use unions around these declarations and select members by table format/content revisions, for example integrated system info V1.8, VRAM info header V2.1, and PowerPlay info V3.
- Command parameter structures define inputs and outputs for firmware command tables. The command's actual control flow lives in ATOM BIOS bytecode or parser code, not here.
- Scratch-register set/clear macros encode a scratch register number, bit shift, and set/clear flag into compact values consumed by external BIOS/driver machinery.
- Flexible-array and offset-based tables require consumers to walk variable-length binary blobs using counts, sizes, and offsets such as `ucNumOfVRAMModule`, `usModuleSize`, `usMemAdjustTblOffset`, `usDPVsPreEmphSettingOffset`, `ptrTransmitterInfo`, `lpAuxRequest`, and `VBIOSImageOffset`.

## State And Data Effects

- The chunk defines no storage and performs no I/O by itself. Its state impact comes from consumers interpreting or writing packed BIOS data structures.
- Scratch-register macros describe shared state between BIOS, driver, ACPI callbacks, and possibly DAL-era components: connected devices, ROM location, TV standard, current backlight level, DPMS state, active devices/CRTCs, LCD panel/refresh info, DOS requests, ACC changes, lid/dock/thermal/system-power changes, I2C busy/completed/aborted bits, and ASIC init state.
- Display and link state is represented by connector/device support tables, transmitter/encoder mappings, PPLL/link-clock options, DP AUX/I2C transaction buffers, HPD IDs, sink type fields, training table offsets, and DFP DPMS status parameters.
- Power and thermal policy state is represented by integrated system info, NB p-state clock/voltage arrays, spread-spectrum settings, legacy PowerPlay modes, voltage-drop indexes, LCD refresh-rate selections, PCIe lane counts, temperature ranges, UVD/video/stutter/multidisplay flags, and overdrive thermal controller metadata.
- Memory state is represented by VRAM module descriptions, MC init register patch blocks, timing tables, memory vendor and density constants, memory type scratch bits, MCuCode metadata, GPIO memory-detection pins, and training register lists.
- ACPI VFCT structs describe system firmware state used to locate GOP VBIOS and LIB1 image blocks by offsets and image lengths inside an ACPI table.

## Dependencies

- This header depends on earlier `atombios.h` definitions outside the chunk: base integer typedefs (`UCHAR`, `USHORT`, `ULONG`), `ATOM_COMMON_TABLE_HEADER`, `ATOM_CLK_VOLT_CAPABILITY`, `ATOM_TDP_CONFIG`, `ATOM_AVAILABLE_SCLK_LIST`, `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, command parameter blocks used as reserved stack allocations, table list structs, device IDs, and many command/table aliases.
- Correct layout depends on the active `#pragma pack(1)` state inherited from earlier in the file. Line 7911 resets packing, then line 7916 reapplies byte packing for the ACPI structures, and line 7974 resets it again.
- Endianness-sensitive bitfield declarations depend on `ATOM_BIG_ENDIAN`, especially `ATOM_MEMORY_SETTING_ID_CONFIG` and `ATOM_CONNECTOR_INFO`. Many consumers still need explicit little-endian conversion when reading BIOS images.
- Variable-length table parsing depends on C compiler support for zero-length or flexible array members used throughout this header (`ucI2CData[]`, `asI2CData[]`, `asSpreadSpectrum[]`, `aulMemData[]`, `VbiosContent[]`).
- In-tree Radeon and AMDGPU consumers visible outside this chunk use `ATOM_INTEGRATED_SYSTEM_INFO_V1_8`, `ATOM_POWERPLAY_INFO_V3`, `ATOM_VRAM_INFO_HEADER_V2_1`, `PROCESS_AUX_CHANNEL_TRANSACTION_PARAMETERS_V2`, `ATOM_SUPPORTED_DEVICES_INFO_2d1`, and `UEFI_ACPI_VFCT`.
- `pptable.h` is included after the guard closes, so any translation unit including `atombios.h` also receives PowerPlay table definitions from that sibling header. That include ordering is part of the exported surface.

## Risks And Failure Modes

- ABI layout drift is the largest risk. Reordering fields, changing widths, changing packing, replacing zero-length arrays incorrectly, or altering aliases can break binary parsing of VBIOS/ACPI data without obvious compile failures.
- The chunk uses many fixed-size placeholder arrays for allocation while comments say the real count is dynamic. Consumers must honor count/size/offset fields rather than blindly iterating the declared array length.
- Several declarations expose variable trailing data after headers. Unsafe consumers can overrun BIOS blobs if they trust offsets, counts, image lengths, or module sizes without validating them against table bounds.
- Scratch-register bit definitions are shared contracts. Duplicate byte-lane and word/lword aliases make it easy to set the wrong bit while still compiling cleanly.
- Some comments are stale or internally inconsistent: Kaveri/Kabini comments mention Trinity display vectors, typos appear in field names/comments, and legacy sections are marked obsolete but still exported.
- `GPIO_PIN_CONTROL_PARAMETERS.ucAction` comments appear reversed relative to `GPIO_PIN_WRITE`/`GPIO_PIN_READ` names, which can mislead implementers even if existing firmware expects the numeric values.
- `INDIRECT_IO_NBMISC` and `INDIRECT_IO_SMU` both use value `5`, so consumers must know whether that aliasing is intentional for the target ASIC generation.
- ACPI VFCT parsing is offset/length sensitive. Malformed firmware can make `VBIOSImageOffset` or `ImageLength` point outside the ACPI table unless every consumer validates bounds.
- Legacy compatibility aliases hide semantic changes. Code using an old name may actually access a newer or unrelated master-table slot, so refactors around these macros need call-site-level validation.

## Unresolved Cross-Chunk References

- The line range begins in the middle of the preceding integrated system info description; the start of that comment and earlier integrated system info versions are outside this chunk.
- Definitions of many referenced base structs, device constants, command table names, object IDs, and PS allocation structs are earlier in `atombios.h`.
- Actual parser behavior for ATOM commands and data tables lives in `atom.c`, Radeon/AMDGPU ATOM BIOS helpers, and VBIOS bytecode, not in this declaration chunk.
- Hardware register semantics for memory timings, MC init blocks, DIG PHY settings, spread spectrum, and scratch registers require ASIC manuals or adjacent generated headers.
- The `pptable.h` content included after line 7979 is outside this chunk but becomes part of the effective include surface of `atombios.h`.
- The file-level include guard opens before this chunk, so guard naming, initial packing setup, and license/provenance context are unresolved here.

