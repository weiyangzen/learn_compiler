# Research: sources/linux/drivers/hid/amd-sfh-hid/amd_sfh_common.h

## Purpose
This header defines common AMD MP2/SFH register helpers, command IDs, device state, and operation tables shared by the PCI, HID client, descriptor, and SFH 1.1 code.

## Important APIs/Data Structures
- `PCI_DEVICE_ID_AMD_MP2` and `PCI_DEVICE_ID_AMD_MP2_1_1` identify supported PCI devices.
- `AMD_C2P_MSG*` and `AMD_P2C_MSG*` macros compute command/response register offsets.
- `enum cmd_id` defines `ENABLE_SENSOR`, `DISABLE_SENSOR`, and `STOP_ALL_SENSORS`.
- `struct amd_mp2_dev` owns PCI device state, MMIO pointers, ops tables, work, mutex, and sensor presence flags.
- `struct amd_mp2_ops` abstracts start/stop, response, interrupts, PM, removal, and HID descriptor/report callbacks.
- `amd_get_c2p_val()` and `amd_get_p2c_val()` select register maps based on `rver`.

## Control Flow
The header has no runtime flow except inline register-offset selection. Runtime files fill `amd_mp2_ops`, then call through the table for platform-specific behavior.

## Dependencies
It includes Linux mutex/PCI APIs and `amd_sfh_hid.h` for input data structures. It references `struct amd_sfh1_1_ops`, supplied by SFH 1.1 initialization headers.

## Integration Points
All AMD SFH implementation files use this as the shared contract. The split between legacy MP2 ops, v2 ops, and SFH 1.1 ops is expressed through `amd_mp2_dev` and `amd_mp2_ops`.

## Risks
Changing register offset macros or bit-sized fields in the ops contract can break firmware communication across several source files. The shared ops table mixes transport and descriptor callbacks, so partially initialized ops are a real failure mode.

## Test/Build Signals
Compile coverage catches missing declarations. Runtime validation comes from successful PCI probe, interrupt clearing, sensor enable/disable responses, and HID report generation on both MP2 and MP2 1.1 hardware paths.
