# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ta_secureDisplay_if.h

## Purpose
`ta_secureDisplay_if.h` defines the shared command buffer ABI for the Secure Display trusted application, primarily querying TA presence and sending region-of-interest CRC data through an I2C-oriented payload.

## Important APIs/Data Structures
Commands are defined in `enum ta_securedisplay_command`: query TA, send ROI CRC, and send ROI CRC V2. Status codes cover success, generic failure, invalid parameters, null pointers, I2C write/init errors, and scratch/CRC read errors. `enum ta_securedisplay_phy_ID` selects physical display paths. Buffer-size constants define 15-byte and 16-byte I2C payloads. The top-level buffer is `struct ta_securedisplay_cmd`.

## Control Flow
The host fills `cmd_id` and the relevant input union member. For query, the TA writes `query_cmd_ret`, expected to be `TA_SECUREDISPLAY_QUERY_CMD_RET`. For ROI CRC commands, the TA builds an I2C buffer in the output union and reports status.

## Dependencies
The header is self-contained apart from fixed-width integer types. Operationally it depends on PSP TA dispatch, display/DIO scratch register access inside the TA, and I2C transport expectations.

## Integration Points
AMDGPU secure display support can include this header to format shared memory for TA calls. The physical ID and ROI index bridge display pipe selection from the driver to firmware.

## Risks
Field ordering and total size are ABI-sensitive. The V1 and V2 output buffers differ by one byte, so callers must select the union member matching the command. The status enum includes several hardware/firmware failure causes that callers should not collapse into generic failure if diagnostics matter.

## Test/Build Signals
Build checks only structure definitions. Runtime validation should include query returning `0xAB`, successful V1/V2 ROI CRC command execution, expected I2C buffer sizing, and correct handling of physical IDs 0-3.
