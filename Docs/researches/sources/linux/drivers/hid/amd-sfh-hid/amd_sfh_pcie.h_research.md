# Research: sources/linux/drivers/hid/amd-sfh-hid/amd_sfh_pcie.h

## Purpose
This header defines AMD MP2 PCIe command/response register layouts, sensor identifiers, bitfields, and public PCI/client functions for the AMD SFH driver.

## Important APIs/Data Structures
- `AMD_C2P_MSG0..2` and `AMD_P2C_MSG3` define legacy register offsets.
- `V2_STATUS`, `HPD_IDX`, and `ACS_IDX` identify v2 status and special sensor IDs.
- `union sfh_cmd_base`, `union cmd_response`, and `union sfh_cmd_param` model firmware command and response registers.
- `struct sfh_cmd_reg` groups command fields with a physical buffer address.
- `enum sensor_idx` names accelerometer, gyroscope, magnetometer, operating-mode, ALS, and special indices.
- `struct hpd_status` decodes human-presence status bits.
- Public declarations include sensor discovery, client init/deinit, and descriptor ops installation.

## Control Flow
There is no direct flow. Runtime files fill command unions and write them to MMIO, then decode response unions after polling.

## Dependencies
It includes `amd_sfh_common.h`, so it inherits the shared device state and operation table. It also depends on Linux bitfield macros through included headers.

## Integration Points
The PCI driver uses these register layouts for start/stop commands. The descriptor code uses sensor IDs and HPD status. The client layer uses declarations for sensor discovery and descriptor callback setup.

## Risks
Bitfield layout and register offsets are firmware ABI. Incorrect field widths, sensor IDs, or status masks can make the driver send malformed commands or parse responses incorrectly.

## Test/Build Signals
Compile coverage catches declaration drift. Runtime signals are successful command polling, correct sensor list enumeration, HPD/ALS data decoding, and compatible behavior on both legacy and v2 MP2 firmware.
