# Research: sources/linux/arch/s390/include/asm/hiperdispatch.h

## Purpose
Declares the public control hooks for s390 HiperDispatch state management.

## Important APIs/data structures
Exports `hd_reset_state()`, `hd_add_core()`, `hd_disable_hiperdispatch()`, and `hd_enable_hiperdispatch()`. No public structures are exposed here.

## Control flow
This header only defines a control surface. Callers can reset internal HiperDispatch bookkeeping, register cores, or toggle the facility on and off through the implementation behind these functions.

## Dependencies
The header is intentionally standalone, which suggests the implementation hides the actual topology/state representation elsewhere.

## Integration points
Likely used during CPU topology setup, boot-time machine-feature enablement, and runtime policy changes related to dispatch placement on IBM mainframe hardware.

## Risks
Because the interface is minimal, all semantics live outside this file; the main risk is callers assuming enable/disable is cheap or unconditional when firmware or topology constraints may apply.

## Test/build signals
Build signals are only symbol resolution. Runtime confirmation would require boot and CPU-hotplug/topology exercises on systems where HiperDispatch support is meaningful.
