# Research: sources/linux/drivers/soc/qcom/ocmem.c

## Purpose
This file implements the On Chip Memory allocator for older Snapdragon OCMEM blocks. It probes the OCMEM controller, initializes clocks and region metadata, and exports a minimal allocation/free API primarily for the graphics client.

## Important APIs/data structures
Exported APIs are `of_get_ocmem()`, `ocmem_allocate()`, and `ocmem_free()`. `struct ocmem` stores device state, MMIO base, clocks, memory resource, hardware profile data, region array, and active allocation bits. `struct ocmem_region` tracks region mode, macro count, macro state, macro size, and region size. `struct ocmem_config` provides compatible-specific region count and macro size.

The main hardware enums are `region_mode` (`WIDE_MODE`, `THIN_MODE`) and `ocmem_macro_state` (`PASSTHROUGH`, `PERI_ON`, `CORE_ON`, `CLK_OFF`). Public buffer/client types come from `<soc/qcom/ocmem.h>`.

## Control flow
Probe waits for SCM availability, allocates state, gets optional `core` and `iface` clocks, maps the control resource, finds the `mem` resource, enables clocks, optionally restores secure config, reads hardware version/profile registers, and builds region metadata from the hardware port/macro count and compatible config.

`of_get_ocmem()` follows a client's `sram` phandle to the OCMEM parent platform device and returns its driver data, deferring until the provider has probed. `ocmem_allocate()` currently accepts only `OCMEM_GRAPHICS`, enforces 64 KiB minimum size/alignment, prevents duplicate allocation per client through `active_allocations`, creates a buffer at offset zero, powers the range to `CORE_ON`, and either locks the region through SCM or programs graphics MPU registers directly. `ocmem_free()` reverses the range to `CLK_OFF`, unlocks or clears MPU registers, frees the buffer, and clears the active bit.

## Dependencies
The driver depends on OF platform devices, optional clocks, MMIO accessors, Qualcomm SCM OCMEM lock/unlock and restore-sec-cfg calls, and the shared OCMEM public header. It also depends on hardware resources named `ctrl` and `mem`.

## Integration points
Clients obtain the provider through a DT `sram` phandle and call the exported allocation APIs. Only graphics is supported by the implementation, with `QCOM_SCM_OCMEM_GRAPHICS_ID` used for secure lock/unlock. Supported compatibles are `qcom,msm8226-ocmem` and `qcom,msm8974-ocmem`.

## Risks
The allocator is intentionally narrow: one graphics allocation, fixed offset zero, no general free-list, and warnings for other clients. `phys_to_offset()` returns zero for out-of-range addresses, which is also a valid offset, so callers should not treat it as a general validator. Region/macro updates are based on offset iteration and can misconfigure power state if hardware profile data or compatible macro sizes are wrong. Secure and non-secure paths program different controls, so platform SCM capability changes affect behavior.

## Test/build signals
Build coverage should include the OCMEM driver and Qualcomm SCM support. Runtime signals include successful clock enable, hardware profile logging, no secure-configuration restore failure, successful `of_get_ocmem()` from a graphics client, allocation only for aligned sizes, and balanced `ocmem_free()` clearing the active allocation bit and power/security state.
