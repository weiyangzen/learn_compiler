# Research: sources/linux/drivers/media/platform/qcom/venus/firmware.h

## Purpose
This header declares the Venus firmware lifecycle and hardware-state control API used by the core driver and PM paths.

## Important APIs/Data Structures
It declares initialization/deinitialization, boot/shutdown, firmware configuration/check, and `venus_set_hw_state()`. It also provides inline wrappers `venus_set_hw_state_suspend()` and `venus_set_hw_state_resume()`.

## Control Flow
The only control flow in this header is the suspend/resume inline wrappers passing `false` or `true` to `venus_set_hw_state()`.

## Dependencies
The header forward-declares `struct device` but uses `struct venus_core` and `bool` from including contexts.

## Integration Points
`core.c` calls these APIs during probe, remove, platform shutdown, and SSR recovery. PM helper code can use the inline wrappers as callbacks for powering firmware CPU state down or up.

## Risks
The API hides secure versus non-secure firmware details behind `venus_set_hw_state()`, so callers must ensure firmware initialization has populated `core->use_tz` and non-secure IOMMU state first. Missing includes for `struct venus_core` are tolerated only because callers include `core.h`.

## Test/Build Signals
Build signals are prototype consistency with `firmware.c` and PM callback users. Runtime signals are successful firmware boot/shutdown, runtime suspend/resume, and platform shutdown without leaked mappings or stuck firmware CPU state.
