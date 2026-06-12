# Research: sources/linux/drivers/net/wireless/ath/ath10k/bmi.h

## Purpose
This header defines the ath10k Bootloader Messaging Interface (BMI) command protocol used during target boot to inspect memory, write firmware/patch data, execute target code, set the application start address, and finish bootloader access.

## Important APIs/Data Structures
- `BMI_MAX_DATA_SIZE`, `BMI_MAX_CMDBUF_SIZE`, `BMI_MAX_LARGE_DATA_SIZE`, and `BMI_MAX_LARGE_CMDBUF_SIZE` define transfer chunk limits.
- `enum bmi_cmd_id` lists BMI commands such as done, read/write memory, execute, set app start, read/write SOC register, target info, ROM patch operations, LZ streaming, and NVRAM processing.
- `struct bmi_cmd` is a packed little-endian command container with command-specific payload unions.
- `union bmi_resp` describes response payloads for memory reads, execute results, SOC reads, target info, ROM patch, and NVRAM processing.
- `struct bmi_target_info` stores decoded target version/type.
- `struct bmi_segmented_file_header` and `struct bmi_segmented_metadata` define segmented firmware metadata and special segment markers.
- Convenience macros `ath10k_bmi_read32()` and `ath10k_bmi_write32()` access host-interest items.
- Function declarations expose BMI start/done, target info, memory/register access, execute, LZ streaming, fast download, and app-start APIs.

## Control Flow
There is no runtime flow in the header. Callers use these declarations during firmware boot before `BMI_DONE`; after that, BMI access is intended to be closed.

## Dependencies
- Includes `core.h` for `struct ath10k`, host-interest helpers, hardware params, and target constants.
- BMI exchange is implemented by transport-specific HIF operations in `bmi.c` callers.
- Uses Linux endian and packed-structure conventions.

## Integration Points
- `bmi.c` implements the declared APIs.
- ath10k core firmware loading uses BMI to download firmware, board data, patches, and set boot entry state.
- HIF transports provide `ath10k_hif_exchange_bmi_msg()` underneath these commands.

## Risks
- BMI is only valid before `BMI_DONE`; using it afterward returns busy and indicates sequencing bugs.
- Command payload layout is shared with target boot ROM/firmware and must remain little-endian and packed.
- Chunk limits and 4-byte alignment affect firmware download correctness.
- Segmented file special length markers overlap normal metadata space and must be interpreted carefully by users.

## Test/Build Signals
- Build signal is successful ath10k core compilation with `bmi.c`.
- Runtime signals include successful target-info exchange, firmware memory writes or fast downloads, optional register reads/writes, start-address programming, and a final BMI done command.
