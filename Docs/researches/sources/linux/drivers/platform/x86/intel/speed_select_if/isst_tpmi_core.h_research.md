# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_tpmi_core.h

## Purpose
Declares the internal interface between the TPMI SST auxiliary-driver wrapper and the TPMI SST core implementation.

## Important APIs/Data Structures
Declares `tpmi_sst_init()`, `tpmi_sst_exit()`, `tpmi_sst_dev_add()`, `tpmi_sst_dev_remove()`, `tpmi_sst_dev_suspend()`, and `tpmi_sst_dev_resume()`. The only exposed type is the forward-used `struct auxiliary_device` from included kernel headers.

## Control Flow
There is no executable flow. `isst_tpmi.c` calls the declarations in probe/remove/suspend/resume order, while `isst_tpmi_core.c` defines the lifecycle behavior and usage counting.

## Dependencies
Includes `linux/auxiliary_bus.h`, tying the interface to auxiliary devices created for Intel VSEC SST TPMI resources.

## Integration Points
Keeps the wrapper module small and lets the large TPMI SST core export a clean lifecycle API under the `INTEL_TPMI_SST` namespace.

## Risks
The header does not encode ownership rules; callers must follow the init/add/remove/exit ordering expected by the core. Adding new lifecycle phases requires updating both files together.

## Test/Build Signals
Build failures appear as unresolved TPMI SST lifecycle symbols or signature mismatches. Runtime signals are indirect through successful auxiliary probe/remove and PM callbacks.
