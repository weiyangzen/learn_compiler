# Research: sources/linux/include/linux/soc/qcom/llcc-qcom.h

## Purpose
Defines Qualcomm LLCC slice IDs, descriptors, EDAC register metadata, driver state, and the public slice activation API.

## Important APIs/Data Structures
`LLCC_*` macros identify use-case slice IDs for CPU, GPU, display, camera, modem, NPU, video, compute, and other clients. `struct llcc_slice_desc` stores slice ID, size, and refcount. EDAC structs describe ECC/status register masks and offsets. `struct llcc_drv_data` holds regmaps, config data, EDAC offsets, lock, bank count, IRQ state, version, and descriptor table. Public APIs get/put descriptors, read slice ID/size, activate, and deactivate slices; disabled builds return null, zero, or `-EINVAL`.

## Control Flow
A client obtains a slice descriptor by use-case UID, activates it before using LLCC-backed traffic, optionally reads ID/size, deactivates when finished, and releases the descriptor.

## Dependencies
Depends on platform devices, regmap, mutex/refcount types, LLCC provider config tables, and `CONFIG_QCOM_LLCC`.

## Integration Points
Qualcomm CPU/GPU/display/camera/video/modem clients use LLCC slice activation to reserve cache behavior. EDAC code uses register metadata for error reporting.

## Risks
Slice IDs are ABI-like within SoC tables. Refcounting must balance activate/deactivate and get/put. Disabled stubs require absent-provider handling.

## Test/Build Signals
Build signals include LLCC-enabled and disabled builds. Runtime signals include descriptor lookup, refcounted activation/deactivation, expected slice size, and ECC IRQ reporting.
