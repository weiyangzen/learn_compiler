# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_telemetry.h

## Purpose
Defines the generic telemetry state, hardware-data descriptor, capability constants, and debugfs-enabled public APIs.

## Important APIs/Data Structures
Key structures are `struct adf_tl_hw_data` and `struct adf_telemetry`; declarations cover init/start/stop/shutdown/run/halt.

## Control Flow
Compile-time `CONFIG_DEBUG_FS` gating turns the telemetry subsystem into no-op inline stubs when debugfs is disabled.

## Dependencies
Depends on Linux mutex/workqueue/types APIs and firmware slice-count definitions.

## Integration Points
Shared between per-generation telemetry description code, generic telemetry management, and telemetry debugfs readers.

## Risks
Many modules access fields in `struct adf_telemetry`, so layout stability matters. Feature-gated no-op stubs also mean callers must tolerate telemetry being absent by design.

## Test/Build Signals
Build success across telemetry users and correct feature gating are the key signals.
