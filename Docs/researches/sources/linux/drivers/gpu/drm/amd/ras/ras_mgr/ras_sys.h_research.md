# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/ras_sys.h

## Purpose

This header provides AMDGPU-specific system wrappers used by rascore when compiled inside the AMDGPU driver. It adapts logging, SOC15 register access, instance mapping, radix-tree deletion, wait-event behavior, and system callback declaration to the AMDGPU environment.

## Important APIs/Data Structures

- Logging macros `RAS_DEV_ERR`, `RAS_DEV_WARN`, `RAS_DEV_INFO`, `RAS_DEV_DBG`, and `RAS_INFO` emit through `dev_*` when an AMDGPU device exists or through `printk` otherwise.
- Register macros `RAS_DEV_RREG32_SOC15()` and `RAS_DEV_WREG32_SOC15()` wrap SOC15 register access using AMDGPU register offsets.
- `RAS_GET_INST()` and `RAS_GET_MASK()` use AMDGPU logical-to-physical IP mapping callbacks when present.
- `ras_radix_tree_delete_iter()` adapts rascore iterator deletion to Linux `radix_tree_delete()`.
- `ras_wait_event_interruptible_timeout()` wraps kernel wait-queue timeout behavior for rascore.
- Declares `amdgpu_ras_sys_fn`.

## Control Flow

- Rascore includes `ras_sys.h` and uses these macros/functions as its platform abstraction.
- Logging and register macros evaluate the provided `dev` pointer as `struct amdgpu_device *` and forward to the appropriate kernel helper.
- The wait wrapper calls `wait_event_interruptible_timeout()` with a callback-style condition used by rascore.

## Dependencies

- Includes Linux printk/dev_printk/mempool headers and `amdgpu.h`.
- Depends on AMDGPU SOC15 register macros, `adev->reg_offset`, and IP mapping callbacks.
- Declares the system callback table implemented in `amdgpu_ras_sys.c`.

## Integration Points

- Included by rascore through `ras.h`, making these wrappers the platform layer for the generic RAS core.
- Used by manager and core files for consistent logging and hardware register access.
- Allows rascore code to remain mostly driver-agnostic while still accessing AMDGPU-specific primitives.

## Risks

- Macros cast `dev` to `struct amdgpu_device *`; passing another pointer type is unsafe.
- Register macros require correct `ip`, `inst`, and register token names; invalid tokens fail at compile time or access wrong offsets.
- The wait wrapper accepts an untyped wait-queue pointer and condition callback, so misuse can compile but fail at runtime.

## Test/Build Signals

- Build signal: rascore files compile with AMDGPU-specific logging/register wrappers and resolve `amdgpu_ras_sys_fn`.
- Runtime signal: RAS logs are device-scoped, SOC15 register reads/writes hit expected instances, and rascore waits wake correctly.
