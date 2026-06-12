# Research: sources/linux/drivers/thermal/intel/intel_hfi.h

## Purpose
This header exposes the small HFI interface used by x86 thermal interrupt and CPU hotplug code while compiling to no-op stubs when HFI support is disabled.

## Important APIs/Data Structures
The public functions are `intel_hfi_init()`, `intel_hfi_online()`, `intel_hfi_offline()`, and `intel_hfi_process_event()`. With `CONFIG_INTEL_HFI_THERMAL` unset, each becomes an inline empty stub.

## Control Flow
There is no internal control flow. Callers can unconditionally call HFI hooks from thermal initialization, CPU online/offline, and package thermal interrupt paths; configuration selects real implementation or no-op behavior.

## Dependencies
The real implementation is `intel_hfi.c`; the header itself only needs the config symbol and basic C declarations. It is included by `therm_throt.c`.

## Integration Points
This file decouples generic Intel thermal throttling code from the optional HFI implementation, keeping the call sites simple and avoiding preprocessor conditionals in the interrupt path.

## Risks
The no-op stubs make missing HFI support silent by design. Callers must not depend on side effects unless the config is enabled.

## Test/Build Signals
Build validation should cover both `CONFIG_INTEL_HFI_THERMAL=y` and disabled configurations. Runtime behavior is represented by HFI netlink events only when the real implementation is compiled.
