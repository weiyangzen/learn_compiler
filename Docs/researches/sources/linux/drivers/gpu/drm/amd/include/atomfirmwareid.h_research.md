# Research: sources/linux/drivers/gpu/drm/amd/include/atomfirmwareid.h

## Purpose

`atomfirmwareid.h` defines symbolic IDs for ATOM BIOS master data tables and master command tables. It is a compact companion to `atomfirmware.h`: the larger header defines the table layouts and slot fields, while this file gives consumers stable enum names for selecting the intended firmware table or command.

## Important APIs/Data Structures

- `enum atom_master_data_table_id` lists VBIOS data-table identifiers such as `VBIOS_DATA_TBL_ID__FIRMWARE_INF`, `LCD_INF`, `SMU_INF`, `GPIO_PIN_LUT`, `GFX_INF`, `POWER_PLAY_INF`, `DISPLAY_OBJECT_INF`, `UMC_INF`, `DCE_INF`, `VRAM_INF`, `INTEGRATED_SYS_INF`, `ASIC_PROFILING_INF`, and `VOLTAGE_OBJ_INF`.
- `enum atom_master_command_table_id` lists firmware command identifiers such as `ASIC_INIT`, `DIGX_ENCODER_CONTROL`, `SET_ENGINE_CLOCK`, `SET_MEMORY_CLOCK`, `SET_PIXEL_CLOCK`, `ENABLE_DISP_POWER_GATING`, `BLANK_CRTC`, `ENABLE_CRTC`, `GET_SMU_CLOCK_INFO`, `SELECT_CRTC_SOURCE`, `SET_DCE_CLOCK`, `PROCESS_I2C_CHANNEL_TRANSACTION`, `DYNAMIC_MEMORY_SETTINGS`, `MEMORY_TRAINING`, `SET_VOLTAGE`, `DIG1_TRANSMITTER_CONTROL`, `PROCESS_AUX_CHANNEL_TRANSACTION`, and `GET_VOLTAGE_INF`.
- Each enum ends with an `UNDEFINED` sentinel, which can be used by lookup code to reject invalid or unmapped requests.

## Control Flow

There is no executable control flow. The implied usage is index selection:

1. Driver code identifies the desired firmware data table or command by enum value.
2. A lookup layer maps the enum value to the matching field/slot in the master table structures defined in `atomfirmware.h`.
3. The firmware offset is resolved and the table header or command parameter contract is validated before use.

The enum order matters because the values are implicit zero-based constants. Any consumer treating them as array indexes depends on this exact ordering.

## Dependencies

- The file is standalone except for its include guard.
- It is included by `atomfirmware.h` at the end, making the IDs available with the ATOM firmware layout definitions.
- Semantically depends on the slot ordering of `atom_master_list_of_data_tables_v2_1` and `atom_master_list_of_command_functions_v2_1`.

## Integration Points

- ATOM table parsers use data table IDs to find VBIOS metadata for firmware info, display topology, GPIOs, power management, VRAM, UMC, and voltage configuration.
- ATOM command callers use command table IDs to select parser functions for clocks, voltages, CRTC control, encoder control, I2C/AUX transactions, and memory training.
- The enums provide a narrow symbolic boundary between driver feature code and the raw master-table field names in `atomfirmware.h`.

## Risks

- Because values are implicit, inserting or reordering enum entries would silently change numeric IDs and break any array-index or serialized use.
- The enum names are more descriptive than the underlying master-table reserved/internal slots, so incorrect mapping logic elsewhere could select the wrong offset while still compiling.
- The header does not encode table version compatibility; callers must still validate table headers and command parameter revisions from `atomfirmware.h`.

## Test/Build Signals

- Compile coverage from AMD DRM code verifies that all referenced IDs remain defined.
- Runtime VBIOS parsing should fail gracefully for `UNDEFINED` or missing-offset table IDs.
- Regression tests should cover ID-to-offset mapping for representative data and command tables and ensure enum order stays synchronized with the master table layout.
