# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_adminq_cmd.h

## Purpose
This header defines iavf Admin Queue command opcodes and selected command/response data layouts shared between software and firmware. It is the firmware ABI description used by the VF driver when constructing AdminQ descriptors and indirect buffers.

## Important APIs/Data Structures
- Firmware API version constants define major/minor versions and MAC-specific minor selection.
- `enum iavf_admin_queue_opc` lists AdminQ opcodes across general commands, resources, proxy, switch/VSI, scheduler, PHY, NVM, virtualization messaging, tunnel/RSS, async events, OEM, and debug operations.
- `IAVF_CHECK_STRUCT_LEN` and `IAVF_CHECK_CMD_LENGTH` provide compile-time structure-size checks.
- `struct iavf_aqc_queue_shutdown` carries the driver-unloading flag for queue shutdown.
- `struct iavf_aqc_vsi_properties_data` is a 128-byte VSI properties block with valid-section flags, switch/security/VLAN/UP/queue/scheduler fields, queue mappings, TC mappings, queueing options, and firmware-written handles/stat ids.
- `struct iavf_aqc_get_veb_parameters_completion` describes VEB parameter completion data.
- `enum iavf_aq_link_speed` defines AQ link speed bit values.
- `struct iavf_aqc_pf_vf_message` overlays virtualization message descriptors.
- `struct iavf_aqc_get_set_rss_key`, `struct iavf_aqc_get_set_rss_key_data`, and `struct iavf_aqc_get_set_rss_lut` define RSS key/LUT command descriptors and payloads.

## Control Flow
- This file has no runtime control flow. Its constants and layouts are consumed when command builders fill `libie_aq_desc` raw parameter areas and indirect buffers before calling AdminQ send helpers.
- Compile-time size checks intentionally fail builds if command layouts drift from firmware-required sizes.

## Dependencies
- Includes `linux/net/intel/libie/adminq.h` for the base AdminQ descriptor ABI.
- Uses Linux fixed-width endian types and bit macros.

## Integration Points
- Used by `iavf_adminq.h`, `iavf_adminq.c`, and `iavf_common.c` to construct queue shutdown, VF/PF messaging, RSS key, and RSS LUT AdminQ commands.
- The VSI properties layout is shared with code that adds/updates/queries VSI contexts in related Intel drivers.

## Risks
- This is firmware ABI. Changing field offsets, sizes, endian annotations, or opcode values can break hardware/firmware communication.
- Bit masks in VSI, RSS, and link-speed fields must match firmware documentation and callers' `FIELD_PREP` usage.
- Static asserts cover structure length but not semantic correctness of masks or enum values.

## Test/Build Signals
- Build-time static asserts validate critical structure sizes.
- Runtime validation comes from successful AdminQ queue shutdown, PF/VF virtchnl messaging, RSS key/LUT get/set, and firmware acceptance of VSI-related commands.
