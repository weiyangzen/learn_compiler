# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_tpmi.c

## Purpose
Provides the auxiliary-driver wrapper for Intel Speed Select Technology over TPMI, delegating core device handling to `isst_tpmi_core.c`.

## Important APIs/Data Structures
Defines an auxiliary driver matching `intel_vsec.sst`, simple PM ops, and wrapper functions `intel_sst_probe()`, `intel_sst_remove()`, `intel_sst_suspend()`, and `intel_sst_resume()`.

## Control Flow
Probe first initializes global TPMI SST character-device/core state via `tpmi_sst_init()`, then adds the specific auxiliary device via `tpmi_sst_dev_add()`. If device add fails it calls `tpmi_sst_exit()`. Remove removes the device and exits the core. Suspend and resume forward the auxiliary device to TPMI SST core helpers.

## Dependencies
Uses auxiliary bus, simple device PM ops, and internal TPMI SST core declarations from `isst_tpmi_core.h`.

## Integration Points
Matches `intel_vsec.sst` auxiliary devices created by Intel VSEC/TPMI plumbing. Imports namespace `INTEL_TPMI_SST` because the core exports the delegated functions there.

## Risks
Core init/exit usage is tied to this wrapper's lifecycle; multiple auxiliary devices rely on core usage counting inside `isst_tpmi_core.c`. Suspend/resume correctness depends entirely on the core preserving feature state.

## Test/Build Signals
Build requires `CONFIG_INTEL_SPEED_SELECT_TPMI`. Runtime signals include successful binding to `intel_vsec.sst`, creation of the TPMI SST misc device by the core, and correct suspend/resume forwarding.
