# Research: sources/linux/drivers/media/platform/qcom/iris/iris_firmware.c

## Purpose
`iris_firmware.c` loads the Qualcomm Iris firmware image into reserved memory, authenticates and resets it through SCM/PAS, configures secure video memory protection, shuts firmware down, and toggles remote hardware state.

## Important APIs/data structures
Exports are `iris_fw_load()`, `iris_fw_unload()`, and `iris_set_hw_state()`. The main helper is `iris_load_fw_to_memory()`. It uses `struct iris_core`, platform `fwname`, `pas_id`, `tz_cp_config_data`, device-tree reserved memory, Linux firmware APIs, qcom MDT loader, and qcom SCM calls.

## Control flow
Firmware load resolves the firmware path from device tree or platform data, validates name length, locates reserved memory, requests the firmware, checks MDT size against the reserved region, memremaps the region, loads MDT segments, then authenticates/resets the PAS. After authentication it iterates secure CP configurations and calls `qcom_scm_mem_protect_video_var()`. Any CP protection failure shuts down PAS before returning. Unload calls `qcom_scm_pas_shutdown()`.

## Dependencies
The file depends on `linux/firmware.h`, qcom SCM firmware interfaces, OF reserved-memory helpers, qcom MDT loader, and `iris_core.h`.

## Integration points
`iris_core_init()` calls `iris_fw_load()` after VPU power-on and before firmware boot. `iris_core_deinit()` calls `iris_fw_unload()`. Runtime PM resume/suspend paths use `iris_set_hw_state()` through HFI common code.

## Risks
Reserved memory size and firmware MDT size must match; otherwise the driver returns a generic load failure. Security calls are platform-specific and failures must leave PAS shut down. The path length guard reserves room for MDT sidecar naming expectations.

## Test/build signals
Signals include successful firmware request from DT override and platform fallback, PAS auth/reset success, CP memory protection success, clean PAS shutdown on close and failure paths, and no reserved-memory mapping leaks.
