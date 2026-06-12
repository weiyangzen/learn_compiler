# Research: sources/linux/drivers/gpu/drm/amd/include/atomfirmware.h

## Purpose

`atomfirmware.h` is the packed ABI contract between AMD SoC15-and-newer ATOM VBIOS firmware and OS/pre-OS GPU drivers. It defines the ROM header, master command table, master data table, versioned VBIOS data-table payloads, command-parameter payloads, ACPI VFCT image wrappers, and scratch-register bit definitions that driver code uses when parsing firmware blobs or invoking ATOM command tables.

The file is intentionally declarative: it contains no executable functions, but its structure layout is executable in practice because firmware parsers cast raw BIOS offsets into these C structs. It ends by including `atomfirmwareid.h`, keeping table ID enums adjacent to the versioned payload schema.

## Important APIs/Data Structures

- `struct atom_common_table_header` is the common prefix for all ATOM data and command tables. `structuresize`, `format_revision`, and `content_revision` drive version dispatch.
- `struct atom_rom_header_v2_2` anchors the ROM image and exposes offsets to the master command table and master data table.
- `struct atom_master_command_function_v2_1` and `struct atom_master_list_of_command_functions_v2_1` map command-table slots to firmware function offsets such as ASIC init, clock changes, display power gating, I2C/AUX transactions, encoder control, and voltage control.
- `struct atom_master_data_table_v2_1` and `struct atom_master_list_of_data_tables_v2_1` map data-table slots to firmware info, LCD info, SMU info, GPIO pin LUT, display object info, DCE/DCN info, VRAM info, integrated system info, ASIC profiling, voltage object info, and related tables.
- Versioned data-table families include `atom_firmware_info_v3_1` through `v3_5`, `lcd_info_v2_1`, `vram_usagebyfirmware_v2_1`/`v2_2`, `display_object_info_table_v1_4`/`v1_5`, `atom_display_controller_info_v4_1` through `v4_5`, `atom_integrated_system_info_v1_11` through `v2_3`, `atom_gfx_info_v2_2` through `v3_0`, `atom_smu_info_v3_1` through `v4_0`, `atom_smc_dpm_info_v4_1` through `v4_10`, `atom_umc_info_v3_1` through `v4_0`, and several VRAM module/header variants.
- Variable-length payloads appear through flexible or one-element arrays such as `gpio_pin[]`, `display_path[]`, `voltage_object[1]`, `umc_reg_list[1]`, and `vram_module[]` placeholders. Consumers must use table sizes, counts, and offsets rather than `sizeof` alone.
- Command parameter structs include `asic_init_parameters_v2_1`, `set_engine_clock_parameters_v2_1`, `set_memory_clock_parameters_v2_1`, `set_voltage_parameters_v1_4`, `compute_gpu_clock_input_parameter_v1_8`, `atom_get_smu_clock_info_parameters_v3_1`, `set_pixel_clock_parameter_v1_7`, `set_dce_clock_parameters_v2_1`, `process_i2c_channel_transaction_parameters`, `process_aux_channel_transaction_parameters_v1_2`, display CRTC controls, DIG encoder/transmitter controls, and external encoder controls.
- Numerous enums define firmware-visible numeric values for CRTC IDs, PLL IDs, encoder modes, spread-spectrum flags, voltage rails, VRAM types, display connector/device tags, DCE caps, UMC config flags, command actions, scratch register masks, and display link-training values.

## Control Flow

There is no runtime control flow in this header. The implied parser flow is:

1. Locate the ATOM ROM header using `OFFSET_TO_ATOM_ROM_HEADER_POINTER`.
2. Interpret the header as `atom_rom_header_v2_2` and read `masterhwfunction_offset` and `masterdatatable_offset`.
3. Interpret master tables through `atom_master_command_function_v2_1` and `atom_master_data_table_v2_1`.
4. Select a table slot by ID or fixed field position, follow its firmware offset, and inspect `atom_common_table_header`.
5. Dispatch to the matching versioned struct by `format_revision` and `content_revision`.
6. For command execution, marshal the exact command parameter struct into parser parameter space, observe workspace sizes from `atom_rom_hw_function_header`, and read back output fields or status overlays.

The file also describes firmware/driver coordination flows in comments, especially frame-buffer reservation behavior in `vram_usagebyfirmware_*` and display hardware setup through DCE/DCN, object-info, and encoder command structures.

## Dependencies

- Requires fixed-width integer and boolean type definitions from the includer or, under `_H2INC`, declares simple `uint32_t`, `uint16_t`, and `uint8_t` typedefs for header-to-include tooling.
- Uses `#pragma pack(1)` for byte-exact BIOS data layout and later restores packing with `#pragma pack()`.
- Includes `atomfirmwareid.h` at the end for master command/data table ID enums.
- Uses compiler support for C bitfields and, in `atom_gpio_voltage_object_v4`, `__counted_by(gpio_entry_num)`, which depends on the kernel/compiler annotation environment.
- Semantically depends on AMD GPU firmware layout, ATOM BIOS parser behavior, object IDs, register definitions, and OS driver code that knows how to validate VBIOS offsets and table revisions.

## Integration Points

- AMD DRM VBIOS parsing code consumes the master table offsets and versioned data structures to discover clocks, voltage rails, VRAM configuration, display topology, firmware reservations, SMU/UMC capabilities, and board-specific tuning.
- Power management and SMU code rely on firmware info, SMU info, SMC DPM info, ASIC profiling, voltage object info, and UMC/VRAM info tables.
- Display code integrates with LCD info, display object info, external display connection info, DC/DCE info, PHY tuning tables, I2C/AUX command parameters, CRTC controls, and DIG encoder/transmitter controls.
- Virtualization and pre-OS/GOP paths integrate through firmware capability flags, VRAM reservation tables, ACPI VFCT/GOP image structures, and scratch-register bit definitions.
- `atomfirmwareid.h` provides symbolic IDs that correspond to the master table slots defined here, allowing code to avoid hard-coded slot numbers.

## Risks

- ABI drift is the central risk. Reordering fields, changing packing, changing bitfield widths, or using the wrong versioned struct corrupts firmware interpretation.
- Many offsets are 16-bit firmware-relative values; consumers must bounds-check every offset and table size before casting raw VBIOS memory.
- Flexible and one-element arrays require size/count validation. Using `sizeof` on the declared struct can under-read or over-read real table contents.
- Endianness and alignment assumptions are hardware/firmware specific. The packed layout avoids padding but can lead to unaligned access hazards on some architectures if consumers do not handle raw data carefully.
- Several command structures use unions or input/output overlays, so stale fields or incorrect action enums can make firmware parser calls perform unintended operations.
- Comments mention legacy and product-specific behavior, especially for VRAM reservations and display tuning. Consumers must branch by revision and ASIC generation rather than assuming the newest layout applies universally.

## Test/Build Signals

- A kernel build that includes AMD DRM is the primary compile signal: it verifies type availability, packing syntax, enums, and all consumers of these structs.
- Static assertions or compile-time checks in consumers, if present elsewhere, should validate critical struct sizes and offsets against firmware expectations.
- Runtime boot logs from AMDGPU VBIOS parsing, display bring-up, SMU initialization, memory training, and VRAM reservation setup are the strongest integration signals.
- Useful negative tests include malformed or truncated VBIOS table blobs, unsupported content revisions, zero offsets, inconsistent table sizes, and variable-length counts that exceed the containing table.
- This file itself has no unit-test hooks; test confidence comes from firmware parser tests, real hardware probe coverage, and successful suspend/resume/display/clock/voltage operations.
