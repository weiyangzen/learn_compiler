# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_securedisplay.c

## Purpose
This file implements common secure display Trusted Application helpers and a debugfs test interface. It prepares PSP shared command buffers, decodes secure display TA status values into logs, and allows debugfs writes to query the TA or send ROI/CRC data for a physical display path.

## Important APIs/Data Structures
Exported APIs are `psp_securedisplay_parse_resp_status`, `psp_prep_securedisplay_cmd_buf`, and `amdgpu_securedisplay_debugfs_init`. The implementation uses `struct psp_context`, `struct ta_securedisplay_cmd`, secure display command/status enums, and the PSP securedisplay context's shared buffer and mutex.

## Control Flow
Status parsing switches on TA status and logs specific errors for generic failure, invalid parameter, null pointer, I2C write/init errors, scratch read errors, CRC read errors, and unknown statuses. Command prep points the command pointer at the PSP shared buffer, clears it, seeds status to generic failure, and writes the command ID. The debugfs write handler copies a small user string, runtime-resumes the DRM device, parses opcode and optional `phy_id`, locks the securedisplay mutex, prepares and invokes the selected TA command, prints output or status errors, unlocks, and releases runtime PM.

## Dependencies
The file depends on AMDGPU core, PSP secure display invocation, `ta_secureDisplay_if.h` types through the header, Linux debugfs, runtime PM, user-copy helpers, and DRM device conversion.

## Integration Points
PSP secure display initialization exposes `securedisplay_test` only when the securedisplay context is initialized. Validation and bring-up can use debugfs to exercise TA query and ROI/CRC paths. Display-specific physical IDs are passed to the TA through `send_roi_crc.phy_id`.

## Risks
The debugfs parser uses simple `sscanf` on a bounded string and does not reject malformed trailing input. In opcode 2, early return for invalid input occurs after runtime PM get but before the final put, creating a potential PM imbalance. The interface is debugfs-only but can still invoke secure TA operations on live hardware.

## Test/Build Signals
Build signals include secure display TA interface definitions and PSP invocation symbols. Runtime signals include creation of `securedisplay_test`, successful opcode 1 TA query logs, opcode 2 I2C buffer output, and error logs for TA status failures.
