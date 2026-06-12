# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/timer/priv.h

## Purpose
Defines the private timer function table and shared NV04 timer callback declarations.

## Important APIs and Data Structures
- Macros/constants: `__NVKM_TIMER_PRIV_H__`, `nvkm_timer`.
- Struct types referenced or declared: `nvkm_timer`, `nvkm_timer_func`, `nvkm_device`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/timer.h`.
- Depends on Nouveau timer subdevice contracts, register constants, spinlocks/list handling, and hardware alarm callbacks.

## Integration Points
- Integrates with Nouveau subdevices that need monotonic hardware time, sleep/wait helpers, or scheduled alarms.
- Generation files provide register-level callbacks consumed by the common timer core.

## Risks
- Timer code sits under waits, alarms, and interrupt scheduling; counter wrap, wrong compare programming, or missed locking can deadlock higher-level initialization.
- Register constants and generation-specific init sequences must match hardware, because failures may appear as unrelated subdevice timeouts.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.
