# Research: sources/linux/drivers/gpu/drm/amd/include/atombios.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4c769f25ea0c_0001: lines 1-5124
- chunk_7a103c981e25_0002: lines 5125-9309

## Synthesized Findings

### chunk_4c769f25ea0c_0001 lines 1-5124

# Chunk Research: chunk_4c769f25ea0c_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/atombios.h`
Line range: 1-5124

## Scope

This chunk is the first 5124 lines of the AMD ATOM BIOS shared header. It defines packed VBIOS/driver ABI constants and records used to locate ATOM ROM tables, command tables, data tables, display topology records, firmware VRAM reservations, GPIO/I2C routing, and the beginning of voltage object metadata.

The chunk is declarative. It has no executable C functions, but it is a large public interface: consumers cast bytes from firmware tables into these structures and pass these parameter blocks to ATOM command-table interpreters. `#pragma pack(1)` at line 191 makes the layout byte-aligned, so field order and size are part of the firmware ABI.

Major regions covered here:

- Lines 1-200: license, include guard, required `ATOM_BIG_ENDIAN` selection, basic device/CRTC/PLL/action constants, panel flags, ROM offsets, and string identifiers.
- Lines 208-413: common table headers, ATOM ROM headers, master command-table index, command-table aliases, and per-command table attribute/header types.
- Lines 417-2578: command-table parameter ABIs for clock computation, clock setting, ASIC init, power gating, DAC/DIG/transmitter/output controls, CRTC programming, I2C, power connector detection, spread spectrum, memory training, legacy LVDS/TMDS/DVO encoders, voltage commands, SMU clock info, and TV encoder control.
- Lines 2586-4386: master data-table index and data-table bodies for multimedia, firmware info, integrated system info, virtualization info, encoder/device IDs, GPIO/I2C, timing modes, LCD/LVDS/eDP panels, spread spectrum, analog TV, DPCD, firmware VRAM reservation, and GPIO pin lookup.
- Lines 4395-5124: component-video data, display object/path tables, external display path records, object record types, connector/encoder/router/bracket records, legacy voltage info/formula/control objects, and the start of V3 voltage object mode constants.

## APIs And Data Layouts

The top-level ABI starts with `ATOM_COMMON_TABLE_HEADER` at line 208. Nearly every table in this chunk embeds that header and carries `usStructureSize`, `ucTableFormatRevision`, and `ucTableContentRevision`. `ATOM_ROM_HEADER` and `ATOM_ROM_HEADER_V2_1` define the ROM signature, BIOS runtime/protected-mode offsets, PCI/subsystem fields, and offsets to the master command and data tables; V2.1 adds `ulPSPDirTableOffset`.

`ATOM_MASTER_LIST_OF_COMMAND_TABLES` maps fixed ordinal slots to command-table offsets. The list is very broad: ASIC init, clock programming, display PLL adjustment, CRTC setup, DAC/DIG/transmitter control, I2C/AUX transactions, spread spectrum, voltage, and firmware services. Lines 357-378 add backward-compatible macro aliases, so old names such as `ReadEDIDFromHWAssistedI2C`, `UNIPHYTransmitterControl`, `LVDSEncoderControl`, and `EnableHW_IconCursor` resolve to newer table slots. `ATOM_MASTER_COMMAND_TABLE` wraps this list with a common header.

Clock and PLL parameter APIs include:

- `COMPUTE_MEMORY_ENGINE_PLL_PARAMETERS` through `_V5`, `COMPUTE_GPU_CLOCK_INPUT/OUTPUT_PARAMETERS_V1_6` and `_V1_7`, plus memory clock parameter versions `_V2_1` through `_V2_3`.
- `SET_ENGINE_CLOCK_PARAMETERS`, `SET_MEMORY_CLOCK_PARAMETERS`, `ASIC_INIT_PARAMETERS`, and their parameter-space allocation variants.
- Bit flags such as `SET_CLOCK_FREQ_MASK`, `USE_MEMORY_SELF_REFRESH_MASK`, `SKIP_SW_PROGRAM_PLL`, SR-IOV boot/uCode flags, PLL control flags, and strobe/performance mode flags.

Display encoder and transmitter APIs are versioned heavily. `DAC_ENCODER_CONTROL_PARAMETERS` handles analog DAC standard/action/pixel clock. `DIG_ENCODER_CONTROL_PARAMETERS` through `_V5` handle DP/LVDS/DVI/HDMI/SDVO modes, link rates, DIG selections, panel mode setup, DP link training commands, stream setup, and link setup. `DIG_TRANSMITTER_CONTROL_PARAMETERS` through `_V1_6` describe PHY/transmitter control, link selection, coherent mode, reference clock source, HPD selection, DP voltage swing/pre-emphasis lane sets, connector object IDs, and front-end encoder selection.

CRTC and pixel-clock APIs include `BLANK_CRTC_PARAMETERS`, `ENABLE_CRTC_PARAMETERS`, `SET_CRTC_OVERSCAN_PARAMETERS`, `SELECT_CRTC_SOURCE_PARAMETERS` through `_V3`, `PIXEL_CLOCK_PARAMETERS` through `_V7`, `SET_DCE_CLOCK_PARAMETERS_V1_1` and `_V2_1`, and `SET_CRTC_TIMING_PARAMETERS`. These encode CRTC IDs, encoder IDs/modes, pixel or DCE clock sources, HDMI deep-color ratios, DP reference-clock generation/bypass, overscan, blanking colors, and timing values.

I2C/AUX-related command parameter APIs include legacy EDID read/write structures (`READ_EDID_FROM_HW_I2C_DATA_PARAMETERS`, `WRITE_ONE_BYTE_HW_I2C_DATA_PARAMETERS`, `SET_UP_HW_I2C_DATA_PARAMETERS`) and data-table I2C routing records later in the chunk (`ATOM_I2C_ID_CONFIG`, `ATOM_GPIO_I2C_ASSIGMENT`, `ATOM_GPIO_I2C_INFO`). `ATOM_I2C_ID_CONFIG` is a bitfield/union wrapper whose interpretation changes for big vs little endian.

`ATOM_MASTER_LIST_OF_DATA_TABLES` and `ATOM_MASTER_DATA_TABLE` mirror the command table pattern for static firmware data. The list includes firmware info, LCD/panel info, GPIO/I2C, VRAM usage, GPIO pin LUT, graphics/power/system info, object header, VRAM info, memory training, voltage objects, and service info. Compatibility aliases map older table names such as `LVDS_Info`, `DAC_Info`, `TMDS_Info`, and `ComponentVideoInfo` to newer slots.

Display topology APIs start around line 4486. `ATOM_OBJECT_HEADER` and `_V3` point to connector/router/encoder/protection/display-path/misc object tables. `ATOM_DISPLAY_OBJECT_PATH`, `ATOM_DISPLAY_EXTERNAL_OBJECT_PATH`, `ATOM_OBJECT_TABLE`, and `ATOM_SRC_DST_TABLE_FOR_ONE_OBJECT` describe object graph routing. `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO` adds fixed external path entries with GUID, AUX/DDC LUT index, HPD LUT index, channel mapping, P/N inversion, external encoder object, and path capabilities.

Object record APIs use `ATOM_COMMON_RECORD_HEADER` followed by typed payloads. Visible record types cover I2C, HPD interrupts, output protection, connector device tags, obsolete DVI/JTAG/FPGA control records, generic GPIO control, DVO connector flow control, connector hardcoded DTDs, router DDC/data-clock muxing, external HPD/AUXDDC LUTs, object links, remote capability, encoder capabilities, bracket layout, and forced TMDS capability.

Voltage APIs are split between command parameters and data objects. Command parameters include `SET_VOLTAGE_PARAMETERS`, `_V2`, `_V1_3`, and `GET_VOLTAGE_INFO_INPUT/OUTPUT_PARAMETER_V1_1` through `_V1_3`, with modes for set voltage, regulator init, phase, leakage ID, SVID2, and EVV voltage. Data objects include legacy `ATOM_VOLTAGE_INFO`, `ATOM_VOLTAGE_FORMULA`, `ATOM_VOLTAGE_FORMULA_V2`, `ATOM_VOLTAGE_CONTROL`, `ATOM_VOLTAGE_OBJECT`, `_V2`, and object-info wrappers. The chunk ends just after `ATOM_VOLTAGE_OBJECT_HEADER_V3` and the first V3 voltage object mode constants.

## Control Flow

There is no runtime control flow in this chunk. The meaningful control flow is compile-time and firmware-interpreter driven:

- The include guard `_ATOMBIOS_H` wraps almost the whole file.
- The header requires `ATOM_BIG_ENDIAN` to be defined before inclusion. If it is absent, preprocessing fails at lines 39-41.
- `_H2INC` switches a small compatibility path for `ULONG`, `UCHAR`, and `USHORT` typedefs and disables several C bitfield struct definitions in favor of raw union access.
- `ATOM_BIG_ENDIAN` controls the order of many bitfields, including table attributes, clock encodings, encoder/transmitter configs, I2C IDs, mode misc info, DP/DVI channel mapping, and encoder capability records.
- Runtime dispatch happens outside this header: driver or firmware code reads a master-table offset, selects a command/data table by fixed slot, checks the table revision, and then interprets the corresponding parameter or data structure version from this header.

Versioned structures imply control decisions in consumers. For example, callers must choose the correct `DIG_ENCODER_CONTROL_PARAMETERS_*` layout by command table content revision, pick the right `PIXEL_CLOCK_PARAMETERS_*` layout by SetPixelClock revision, and treat LCD/LVDS table revisions differently (`ATOM_LVDS_INFO`, `_V12`, `ATOM_LCD_INFO_V13`).

## State And Data Model

The persistent state represented by this chunk is firmware-provided binary data and parameter-space scratch data, not ordinary kernel-owned state.

Most numeric clock fields use 10 kHz units, with exceptions called out inline: `PIXEL_CLOCK_PARAMETERS_V7.ulPixelClock` is in 100 Hz units, some DCE clock flows return actual frequencies, voltage can be mV or 0.01 mV depending on EVV output version, and power/current fields use their own units. Many fields are dual-use input/output members; PLL calculators return divisors in the same parameter block used for requested clock input.

Several data structures use flexible or variable-length arrays:

- `ATOM_GPIO_PIN_LUT.asGPIO_Pin[]`
- `ATOM_DISPLAY_OBJECT_PATH.usGraphicObjIds[]`
- `ATOM_DISPLAY_OBJECT_PATH_TABLE.asDispPath[]`
- `ATOM_OBJECT_TABLE.asObjects[]`
- `ATOM_CONNECTOR_DEVICE_TAG_RECORD.asDeviceTag[]`
- `ATOM_OBJECT_GPIO_CNTL_RECORD.asGpio[]`
- `ATOM_BRACKET_LAYOUT_RECORD.asConnInfo[]`

Parsing these safely depends on containing table sizes, record sizes, and object offsets rather than C `sizeof()` alone.

Device state is encoded mostly as bit vectors and ID namespaces. `ATOM_DEVICE_*_INDEX` and `ATOM_DEVICE_*_SUPPORT` map CRT/LCD/TV/DFP/CV devices to support bits. Encoder IDs distinguish internal DAC/TV/DVO/DIG instances and external encoders. Connector type macros distinguish VGA, DVI variants, HDMI, LVDS, DisplayPort, and case-specific connectors. Panel state is encoded in `ATOM_PANEL_MISC_*`, V13 LCD misc flags, LCD special handling capability flags, and DPCD capability bytes.

Firmware-reserved VRAM state is modeled with fixed offsets for HW cursor/icon surfaces, EDID storage, DTD/STD timing tables for multiple devices, DP training data, and stack storage. `ATOM_VRAM_RESERVE_SIZE` derives a reserved size in KB, while `ATOM_VRAM_USAGE_BY_FIRMWARE` and `_V1_5` describe the actual reservation filled at runtime by BIOS logic.

GPIO state is described at several levels: I2C GPIO assignments, generic GPIO pin LUT entries, component-video GPIO mode data, object GPIO control records, HPD records, and router mux records. The same `GPIO_ID` namespace is reused for voltage control, AC/DC switch, VRHOT, PCC, efuse cut, DRAM self-refresh, and thermal interrupt pins.

## Dependencies

This header depends on Linux/driver typedefs for `UCHAR`, `USHORT`, and `ULONG` unless `_H2INC` supplies them. It also depends on callers defining `ATOM_BIG_ENDIAN` consistently with the target ABI. The packed layout depends on compiler support for `#pragma pack(1)` and the C bitfield ordering selected by the preprocessor branches.

Several identifiers in comments and field meanings are defined outside this chunk or outside this file:

- Object and connector IDs are referenced as being defined in `objectid.h`.
- PowerPlay, voltage dependency, and PP table concepts are referenced but not defined here.
- Hardware register details for GPIO/I2C masks, PLLs, DCE clocks, SMU/DFS, DPCD bytes, and VRM IDs are interpreted by AMDGPU display/power code and hardware specs.
- The final file includes `pptable.h` after the include guard, but that include is beyond this chunk and is not part of this line range.

The visible ABI also depends on command/data tables in actual VBIOS images being revision-compatible with these definitions. A consumer must combine the table offset from the master table, the common table revision fields, and the appropriate versioned structure from this header.

## Risks

The largest risk is ABI drift. These structures are byte-packed firmware contracts; adding padding, changing field types, moving fields, or relying on natural alignment would break parsing and command execution against existing VBIOS images.

Bitfields are high risk across endian and compiler boundaries. The header tries to compensate with `ATOM_BIG_ENDIAN` branches, but code that bypasses the provided raw union accessors or assumes little-endian bit ordering can misread flags such as table attribute sizes, clock flags, encoder selectors, I2C IDs, channel mappings, and capability bits.

Many structures are versioned but similarly named. Passing a V5 DIG encoder command to a table expecting V3, or parsing `PIXEL_CLOCK_PARAMETERS_V7` as V5/V6, would reinterpret unrelated fields as action, mode, clock, or reserved data. Several macros deliberately alias old names to new table slots, which preserves compatibility but can hide semantic changes.

Several comments identify obsolete, renamed, or incorrect definitions. Examples include `MPLL_CNTL_FLAG_BYPASS_AD_PLL` being a wrong-name alias, DFP/TV/LVDS legacy aliases, old external encoder control records replaced by GPIO control records, and `ATOM_ENCODER_CAP_RECORD_HBR2` being repurposed as MST enable after SI. Automated migration or documentation should preserve these historical aliases.

Offset and length parsing risks are substantial. Object tables and record lists use offsets and flexible arrays inside a firmware blob. A corrupt or unexpected VBIOS can point outside the containing table, overlap records, or advertise inconsistent sizes. Safe consumers need bounds checks against `usStructureSize`/record size and the ROM image length.

The chunk boundary cuts the voltage object V3 section immediately after the mode constants begin. Any report or generator using only this chunk would know the V3 header and mode IDs but not the concrete V3 object body layouts that those mode IDs reference.

## Unresolved Cross-Chunk References

- Lines after 5124 continue the V3 voltage object definitions referenced by `VOLTAGE_OBJ_GPIO_LUT`, `VOLTAGE_OBJ_VR_I2C_INIT_SEQ`, `VOLTAGE_OBJ_PHASE_LUT`, `VOLTAGE_OBJ_SVID2`, `VOLTAGE_OBJ_EVV`, and leakage LUT constants.
- Later chunks likely define the rest of `VoltageObjectInfo`, power-source/service tables, additional data-table definitions, legacy PowerPlay tables, compatibility aliases, the closing include guard, and the trailing `pptable.h` include.
- Object IDs, connector IDs, and ASIC encoder IDs referenced in comments require `objectid.h` or surrounding AMDGPU headers for complete enum meaning.
- Command-table execution semantics are outside this header. The parameter layouts here must be paired with the ATOMBIOS parser/interpreter and AMDGPU callers to understand side effects such as PLL programming, link training, voltage regulator I2C sequences, GPIO writes, and VRAM reservation setup.
- Firmware table validation rules are not specified here beyond size/revision fields and comments. Cross-chunk or consumer research is needed to determine how Linux validates ATOM ROM offsets, table sizes, object record chains, and malformed VBIOS data.


### chunk_7a103c981e25_0002 lines 5125-9309

# Chunk Research: chunk_7a103c981e25_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/atombios.h`
Line range: 5125-9309

## Scope

This chunk is the final and largest tail section of `atombios.h`. It defines ATOMBIOS binary ABI layouts for voltage objects, ASIC profiling/AVFS, SMU/GFX and power-source tables, APU integrated-system-info revisions, spread-spectrum records, BIOS scratch-register bitmaps, command parameter blocks, memory/VRAM tables, VESA/VBE blocks, display-output/DP/AUX/I2C service tables, DIG transmitter analog setting tables, legacy supported-device/TMDS/DVO/XTMDS tables, legacy PowerPlay tables, compatibility aliases, service-signing metadata, and UEFI VFCT ACPI payload structs.

There is no ordinary executable function body here. The effective APIs are C typedefs, unions, bit masks, revision constants, packed-layout directives, flexible arrays, one-element placeholder arrays, and macro helpers used by driver, BIOS parser, and VBIOS command-table callers.

## APIs and ABI Surfaces

- Voltage object v3 family at lines 5126-5231:
  - `VOLTAGE_LUT_ENTRY_V2`, `LEAKAGE_VOLTAGE_LUT_ENTRY_V2`.
  - `ATOM_I2C_VOLTAGE_OBJECT_V3`, `ATOM_GPIO_VOLTAGE_OBJECT_V3`, `ATOM_LEAKAGE_VOLTAGE_OBJECT_V3`, `ATOM_SVID2_VOLTAGE_OBJECT_V3`, `ATOM_MERGED_VOLTAGE_OBJECT_V3`, `ATOM_EVV_VOLTAGE_OBJECT_V3`.
  - `ATOM_VOLTAGE_OBJECT_V3` is a discriminated union whose active member is selected by the common voltage-object header's mode. `ATOM_VOLTAGE_OBJECT_INFO_V3_1` stores three voltage objects.
  - Variable-tail arrays appear in I2C/GPIO/leakage objects; parsers must use header size/mode/count/sentinel semantics rather than `sizeof` the union alone.

- ASIC profiling and AVFS tables at lines 5234-5621:
  - Base `ATOM_ASIC_PROFILING_INFO`, v2.1 ELB/leakage-bin offset table, and v3.1 through v3.6 EVV/AVFS parameter tables.
  - `EFUSE_LOGISTIC_FUNC_PARAM` and `EFUSE_LINEAR_FUNC_PARAM` encode formulas for efuse-to-measured-value conversion.
  - Later revisions add RO fuse parameters, speed-model coefficients, sign bytes, margin controls, DPM derate arrays, load-line slope, AVFS mean/sigma constants, GB droop/fuse tables, and enable flags.

- SMU/GFX/power-source and clock-voltage capability tables at lines 5624-5728:
  - `ATOM_SCLK_FCW_RANGE_ENTRY_V1`, `ATOM_SMU_INFO_V2_1`, `ATOM_GFX_INFO_V2_1`, `ATOM_GFX_INFO_V2_3`.
  - `ATOM_POWER_SOURCE_OBJECT` and `ATOM_POWER_SOURCE_INFO` define PCIe/6-pin/8-pin source metadata with sensor type masks.
  - `ATOM_CLK_VOLT_CAPABILITY` and `_V2` provide SCLK/voltage and display-clock/voltage mapping records.

- Integrated/Fusion system-info revisions at lines 5730-6589:
  - `ATOM_INTEGRATED_SYSTEM_INFO_V6`, `_V1_7`, `_V1_8`, `_V1_9`, `_V1_10`, plus `ATOM_FUSION_SYSTEM_INFO_V1`, `_V2`, `_V3`.
  - These revisions carry APU board parameters such as boot-up engine clocks, firmware/core reference clocks, UMA channel config, LVDS/eDP backlight and spread-spectrum values, capability bitfields, external display connection offset, DP/eDP voltage-swing mode fields, camera data, and display-clock voltage mapping.
  - `ATOM_TDP_CONFIG_BITS` is endian-sensitive, wrapped by `ATOM_TDP_CONFIG`.

- I2C device setup, spread-spectrum, and scratch state at lines 6592-7158:
  - `ATOM_I2C_DATA_RECORD`, `ATOM_I2C_DEVICE_SETUP_INFO`, `ATOM_ASIC_MVDD_INFO`.
  - `ATOM_ASIC_SS_ASSIGNMENT`, `_V2`, `_V3`, and `ATOM_ASIC_INTERNAL_SS_INFO`, `_V2`, `_V3`.
  - BIOS scratch register definitions for S0-S9 define device connection, ROM location, TV standard, active/CRTC state, panel refresh, DOS requests, ACC changes, power/lid/dock/I2C/thermal events, display rotation, I2C busy/completed/aborted states, and packed set/clear operation codes.
  - Driver helper macros `GetIndexIntoMasterTable`, `GET_COMMAND_TABLE_COMMANDSET_REVISION`, and `GET_COMMAND_TABLE_PARAMETER_REVISION` have C and C++ variants.

- VBIOS command parameter blocks at lines 7163-7386:
  - Memory PLL init, GPIO pin control, scaler enable, hardware icon cursor, graph surface enable v1.1-v1.4, memory cleanup, display surface size v1/v2, palette data control, interrupt service v2, efuse read parameters, indirect I/O access, and OEM I2C info.
  - Many `*_PS_ALLOCATION` aliases reserve command-table scratch parameter space by embedding unrelated reservation structs; callers must match command table revision.

- TV/VESA/memory/MC/VRAM structures at lines 7388-8082:
  - TV mode lookup and scaler-filter pointer tables.
  - Standard VESA timing and VESA-to-internal-mode lookup.
  - Memory vendor blocks, endian-sensitive memory setting IDs, init register blocks, MC init parameter tables, memory density/vendor constants, MCU code header, VRAM module revisions v1-v8, VRAM info headers v2-v4/v2.1/v2.2, DRAM data remap, VRAM GPIO detection, and memory training tables.
  - VRAM revisions are size/version driven. Several table fields are offsets to later data blocks, and several one-element arrays are allocation placeholders for variable-length serialized payloads.

- SW I2C, VBE, BIOS INT, display-output, AUX/DP/I2C service, and HW misc at lines 8085-8568:
  - Software I2C control/data parameter blocks and command constants.
  - VESA/VBE 1.2/2.0/3.0 compatible info blocks and flat-panel info.
  - BIOS extended function and subfunction codes for device detection/switching, panel control, display info, video state, DPMS, lid/thermal/critical-state notices.
  - Display-output tables `ATOM_DISP_OUT_INFO`, `_V2`, `_V3`, transmitter/encoder info, display clock IDs, display caps, and device priority.
  - AUX and I2C transaction parameters, DP encoder service v1/v2, DPCD training table address macros, HW misc operation parameter blocks, and hardware block instance selection masks.

- DIG transmitter, PHY analog, harvesting, ROM header, and memory-type scratch at lines 8570-8726:
  - `DIG_TRANSMITTER_INFO_HEADER_V3_1`, `_V3_2`, `_V3_3` are offset tables to DP/eDP voltage swing/pre-emphasis, PHY analog, PHY PLL, and spread-spectrum data.
  - `CLOCK_CONDITION_*`, `PHY_CONDITION_*`, and `PHY_ANALOG_SETTING_*` describe conditional register/value lists.
  - `GFX_HAVESTING_PARAMETERS` defines CU/RB/PRIM harvesting requests.
  - `VBIOS_ROM_HEADER` maps PCI ROM/VBIOS header fields and offsets.
  - MC scratch constants map memory-type encodings to strings.

- Obsolete/legacy display and PowerPlay data at lines 8732-9088:
  - Old `ATOM_DAC_INFO`, `COMPASSIONATE_DATA`, supported device info v1/v2/v2.1, TMDS and xTMDS info, DVO encoder control, DFP DPMS status change.
  - Legacy `ATOM_POWERMODE_INFO` v1-v3 and `ATOM_POWERPLAY_INFO` v1-v3, plus power misc flags and OverDrive thermal controller IDs.

- Compatibility aliases and final binary trailer structures at lines 9095-9308:
  - Numerous aliases map old master/data table and command names to newer names.
  - Additional pseudo-device aliases for DFP1I/DFP1X/DFP2I and TV2 extend scratch/device masks.
  - `#pragma pack()` is reset, then `#pragma pack(1)` is used for service-signing metadata and AMD ACPI/VFCT structures, before a final `#pragma pack()` and `#endif`.
  - `#include "pptable.h"` appears after the `_ATOMBIOS_H` include guard closes, which means including `atombios.h` also pulls in PowerPlay table definitions outside this guard.

## Control Flow and Data Flow

- Table revision is the primary dispatch mechanism. Callers inspect `ATOM_COMMON_TABLE_HEADER.ucTableFormatRevision` and `ucTableContentRevision` via the macros at lines 7145-7158, then cast to the matching revisioned struct. This is critical for ASIC profiling, integrated system info, VRAM info, PowerPlay, and display-output tables.
- Voltage-object interpretation is header-mode driven. `ATOM_VOLTAGE_OBJECT_V3` is a union; fields such as I2C control address/offset, GPIO LUT, leakage LUT, SVID2 pins, or EVV DPM entries are meaningful only for the matching voltage mode.
- Many binary tables encode control flow as offsets:
  - Integrated-system tables include `usExtDispConnInfoOffset`.
  - ASIC profiling v2.1 uses leakage-bin and ELB ID/level array offsets.
  - GFX info v2.3 points to EDC/DIDT low/high leakage tables.
  - VRAM and MC tables point to init blocks, register arrays, ucode arrays, DRAM remap arrays, per-tile adjustment arrays, and PHY init tables.
  - DIG transmitter headers point to PHY/eDP analog setting lists.
  - TV/VBIOS/VFCT headers point to LUTs, ROM structures, GOP VBIOS content, and library content.
- BIOS command tables use parameter structs as call contracts. Fields named `ucAction`, `ucEnable`, `ucCmd`, `ucFlag`, `ucStatus`, or unioned input/output fields determine behavior for GPIO, scaler, palette, interrupt, AUX, DP, I2C, HW misc, and display surface operations.
- Scratch-register macros define a shared state protocol between firmware, VBIOS, and driver. Set/clear command macros combine a scratch-register index, bit shift, and set/clear flag into compact operation values.
- Memory/VRAM parsing is sequential and size-driven. Module records carry size/version/count fields, and some older structures include placeholder arrays sized as one for allocation only.

## State and Invariants

- All structs in this file are binary firmware ABI, not normal in-memory domain models. Layout, alignment, field order, integer width, and endianness are semantically significant.
- `ATOM_COMMON_TABLE_HEADER` is the common state prefix for most data tables; readers depend on it for revision and length.
- `ATOM_BIG_ENDIAN` controls bitfield ordering in at least `ATOM_TDP_CONFIG_BITS`, `ATOM_MEMORY_SETTING_ID_CONFIG`, and `ATOM_CONNECTOR_INFO`.
- Count and size fields constrain variable records:
  - Voltage GPIO/leakage entry counts and I2C LUT sentinel.
  - Power source object count.
  - Spread-spectrum assignment count implicit in table size for v2/v3.
  - VRAM module count and module size/version fields.
  - PowerPlay `ucSizeOfPowerModeEntry` and `ucNumOfPowerModeEntries`.
  - Service-info `ucholesNo` and trailing hole array.
- Several comments identify units: clocks commonly use 10 kHz units; voltages use mV or 0.01 mV/100000 fixed-point depending on table; memory sizes appear as 16 MB units, MB, 8 KB blocks, or 512-byte ROM-size units depending on context.
- Some symbolic aliases intentionally duplicate numeric values, e.g. `ATOM_ASIC_PROFILE_ID_EFUSE_VOLTAGE` and `ATOM_ASIC_PROFILE_ID_EFUSE_PERFORMANCE_VOLTAGE` both equal 1.

## Dependencies

- Depends on earlier definitions in `atombios.h` outside this chunk:
  - Primitive typedefs `UCHAR`, `USHORT`, `ULONG`.
  - `ATOM_COMMON_TABLE_HEADER`, `ATOM_VOLTAGE_OBJECT_HEADER_V3`, `VOLTAGE_LUT_ENTRY`, `ATOM_LEAKID_VOLTAGE`, `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, `ATOM_I2C_ID_CONFIG_ACCESS`, `ATOM_DTD_FORMAT`, `ATOM_MASTER_LIST_OF_COMMAND_TABLES`, `ATOM_MASTER_LIST_OF_DATA_TABLES`, command parameter structs used as `*_PS_ALLOCATION` reservations, and device/object constants such as `ATOM_DEVICE_*`.
- Depends on compiler and language context:
  - `offsetof` in C mode.
  - C++ casts in `GetIndexIntoMasterTable` when `__cplusplus` is set.
  - Flexible array members and legacy one-element arrays.
  - `#pragma pack` support and correct restoration of packing state.
- Depends on external firmware/BIOS contracts:
  - ATOMBIOS command table revisioning.
  - VBIOS scratch register meanings.
  - VESA/VBE ABI field layout.
  - ACPI VFCT/GOP image layout.
- Pulls `pptable.h` after this header guard at line 9308, so users of `atombios.h` transitively depend on PowerPlay table definitions and any include guards in `pptable.h`.

## Risks and Porting Notes

- Layout drift is the largest risk. Any translation to another language or parser must preserve packed ABI layout where intended, exact field widths, endian-sensitive bitfield order, flexible-array behavior, and placeholder-array semantics.
- `sizeof` is unsafe for many records. Tables with `[]` or `[1]` tails require size/count/offset parsing from the containing BIOS table.
- Revision mismatch can silently reinterpret fields. Integrated system info, ASIC profiling, VRAM info, PowerPlay, and display output have similar-looking revisioned structs with incompatible tails.
- Offset fields must be bounds-checked against the containing firmware image or table length before dereferencing; many comments describe pointer-like offsets but do not define validation rules locally.
- The scratch masks mix 32-bit aggregate masks with byte-specific `b0`/`b1`/`b2`/`b3` variants. Conflating these can set the wrong firmware state.
- Several comments contain typos or stale notes, including obsolete sections and "remove when driver is ready" comments. Treat comments as ABI hints, not proof that a field is unused.
- The `GPIO_PIN_CONTROL_PARAMETERS.ucAction` comment appears inverted relative to the `GPIO_PIN_WRITE`/`GPIO_PIN_READ` macro names; consumers should verify behavior in command-table interpreter code before relying on the comment.
- The final `#include "pptable.h"` outside the include guard can surprise include-order assumptions. Re-including `atombios.h` may skip this file's guarded body but still process `pptable.h` unless `pptable.h` has its own guard.

## Unresolved Cross-Chunk References

- Earlier voltage object modes such as `VOLTAGE_OBJ_VR_I2C_INIT_SEQ`, `VOLTAGE_OBJ_GPIO_LUT`, `VOLTAGE_OBJ_PHASE_LUT`, `VOLTAGE_OBJ_SVID2`, `VOLTAGE_OBJ_MERGED_POWER`, and `VOLTAGE_OBJ_EVV` are referenced but not defined in this chunk.
- Earlier data table and command table master-list structs are required for `GetIndexIntoMasterTable`.
- Earlier device, encoder, connector, display, CRTC, scaler, cursor, and command-table constants are used by comments and aliases but not all defined here.
- `ATOM_EXTERNAL_DISPLAY_CONNECTION_INFO`, `ATOM_I2C_ID_CONFIG_ACCESS`, `ATOM_DTD_FORMAT`, `ENABLE_CRTC_PARAMETERS`, `ENABLE_YUV_PS_ALLOCATION`, `WRITE_ONE_BYTE_HW_I2C_DATA_PARAMETERS`, and related command reservation structs are defined outside this chunk.
- `ATOM_DP_TRAINING_TBL_ADDR` is used as the base for DPCD helper addresses but is not defined in this range.
- `ATOM_INIT_REG_BLOCK`, `ATOM_REG_INIT_SETTING`, and memory/VRAM structs defined here point to register semantics and MC/PHY register constants that live elsewhere.
- `pptable.h` is included after the guard and likely supplies PowerPlay/PPLIB structures that should be researched as a separate source file.

