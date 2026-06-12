# Research: sources/linux/arch/x86/include/asm/platform_sst_audio.h

## Purpose
Defines the x86 platform-data structures and Merrifield-specific IDs used by Intel SST/LPE audio platform drivers.

## Important APIs/Data Structures
- The Merrifield task and pipe enums (`sst_audio_task_id_mrfld`, `sst_audio_device_id_mrfld`) define the firmware-visible pipeline and task identifiers.
- `struct sst_dev_stream_map`, `struct sst_platform_data`, and `struct sst_platform_info` describe how Linux-side stream/device mappings and platform capabilities are handed to the SST driver.
- `struct sst_info`, `struct sst_lib_dnld_info`, `struct sst_res_info`, and `struct sst_ipc_info` capture memory layout, resource windows, firmware download metadata, and mailbox/IPC offsets.
- `add_sst_platform_device()` is the exported entry point for registering the platform device wiring.

## Control Flow
This header is descriptive rather than algorithmic. Control lives in the drivers that populate these structures and then call `add_sst_platform_device()` to instantiate the platform.

## Dependencies
- Includes: none.
- Named types declared locally include `enum sst_audio_task_id_mrfld`, `enum sst_audio_device_id_mrfld`, `struct sst_dev_stream_map`, `struct sst_platform_data`, `struct sst_dev_stream_map`, `struct sst_info`, `struct sst_lib_dnld_info`, `struct sst_res_info`, ....
- Callable surface visible from this header includes `add_sst_platform_device`.

## Integration Points
- Used by Intel SST/LPE audio platform code, firmware-loading logic, and ACPI resource consumers on the relevant x86 SoCs.

## Risks
- These structures are effectively firmware/platform contracts; changing field meanings or enum values can misroute streams or map the wrong hardware windows.

## Test/Build Signals
- Validation comes from SST/LPE driver builds and platform bring-up on Merrifield-style hardware descriptions.
