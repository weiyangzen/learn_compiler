# Research: sources/linux/drivers/firmware/qcom/qcom_tzmem.h

## Purpose
This private header declares the SCM-facing enable hook for the Qualcomm TrustZone memory allocator. It keeps allocator initialization internal to firmware drivers rather than exposing it as a broad public API.

## Important APIs/Data Structures
The only declaration is `int qcom_tzmem_enable(struct device *dev);`, with a forward declaration for `struct device`. It complements the public allocator declarations in the external Qualcomm firmware headers.

## Control Flow
There is no runtime control flow in the header. The declared function is called by `qcom_scm_probe()` before creating SCM memory pools and before publishing SCM availability.

## Dependencies
The header depends only on a Linux device forward declaration. Its implementation in `qcom_tzmem.c` depends on the configured allocator mode and optional SHM Bridge support.

## Integration Points
`qcom_scm.c` includes this private header to enable TZMem once the SCM platform device and reserved memory setup are available. Keeping this header local prevents arbitrary drivers from reinitializing the singleton allocator.

## Risks
Because only the enable hook is private, callers must use the public TZMem pool APIs after SCM has initialized the allocator. Multiple enable attempts return an error in the implementation, so probe ordering must avoid duplicate SCM devices.

## Test/Build Signals
Build signal is successful compilation of `qcom_scm.c` and `qcom_tzmem.c` together. Runtime signal is that SCM probe can call `qcom_tzmem_enable()` successfully before creating `devm_qcom_tzmem_pool_new()` pools.
