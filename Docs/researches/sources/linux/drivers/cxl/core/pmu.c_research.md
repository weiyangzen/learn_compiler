# Research: sources/linux/drivers/cxl/core/pmu.c

## Purpose
This file is a small device-model wrapper for CXL PMU instances. It allocates a `cxl_pmu` object, names it according to the associated device and index, registers it on the CXL bus, and arranges managed teardown.

## Important APIs and Data Structures
`cxl_pmu_type` is the device type defined here.

The only exported API is `devm_cxl_pmu_add(struct device *parent, struct cxl_pmu_regs *regs, int assoc_id, int index, enum cxl_pmu_type type)`.

`struct cxl_pmu` fields touched here are `assoc_id`, `index`, `type`, `base`, and the embedded `struct device`.

## Control Flow
`devm_cxl_pmu_add()` allocates a PMU object, stores the association metadata and register base, initializes the embedded device, sets the parent/bus/type, chooses a device name based on `pmu->type`, adds the device, and finally registers a devm action that will unregister the device on teardown.

On failure after allocation, the function drops the device reference through `put_device()`, letting `cxl_pmu_release()` free the object when appropriate.

## Dependencies
This file depends on CXL PMU register descriptions (`struct cxl_pmu_regs`) and the generic CXL bus from `core.h`.

It has minimal interaction with the rest of the listed files beyond sharing the common device model and CXL bus namespace.

Kernel dependencies are standard device registration and managed cleanup helpers.

## Integration Points
The PMU object created here is expected to hang under some already-created CXL parent device, likely a memdev or related object that owns the PMU register space.

Because it exports `devm_cxl_pmu_add()`, other core or driver code can add PMU children without duplicating device-model boilerplate.

## Risks
The `switch` in `devm_cxl_pmu_add()` currently only handles `CXL_PMU_MEMDEV`. Additional PMU types would require code changes here or they will leave `rc` uninitialized at naming time.

This file does not validate the PMU register base beyond storing it, so downstream PMU consumers must ensure the supplied registers are already mapped and correct.

## Test and Build Signals
There are no tests in this file.

Practical runtime signals are successful creation of `pmu_mem<assoc>.<index>` devices and cleanup through managed unregister on parent teardown.
