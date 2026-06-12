# Research: sources/linux/drivers/gpu/drm/msm/adreno/adreno_device.c

## Purpose
`adreno_device.c` is the platform-driver and component binding layer for the MSM Adreno GPU driver. It parses device-tree chip IDs, selects the matching Adreno GPU catalog entry, initializes the GPU through family-specific callbacks, manages runtime/system PM glue, exposes module parameters, and registers/unregisters the platform driver.

## Important APIs/data structures
- Module parameters include `hang_debug`, `snapshot_debugbus`, `enable_preemption`, `disable_acd`, and private `skip_gpu`.
- `gpulists[]` aggregates external family catalogs from A2xx through A8xx.
- `adreno_info()` returns the `struct adreno_info` matching a chip ID and optional machine compatibility.
- Public functions are `adreno_load_gpu()`, `adreno_has_gpu()`, `adreno_register()`, and `adreno_unregister()`.
- Platform/component objects include `a3xx_ops`, `dt_match`, `adreno_pm_ops`, and `adreno_driver`.

## Control flow
- `find_chipid()` first parses modern compatible strings such as `qcom,adreno-XYZ.W` or `qcom,adreno-xxxxxxxx`, then falls back to legacy `qcom,chipid` with a warning.
- `adreno_has_gpu()` respects `skip_gpu`, parses the chip ID, and rejects unknown revisions before the component bind path is attempted.
- `adreno_bind()` fills static platform config, stores the GPU platform device in DRM private data, looks up catalog info, sets private capability flags, calls the family-specific `info->funcs->init()`, and discovers interconnect paths.
- `adreno_load_gpu()` retrieves the probed GPU, loads firmware and optional microcode, enables runtime PM, powers up the GPU, performs `msm_gpu_hw_init()` under `gpu->lock`, puts the autosuspend reference, and initializes debugfs if enabled.
- System suspend parks scheduler work queues, waits up to one second for active submissions to retire, then force-suspends runtime PM; resume restarts schedulers and force-resumes runtime PM.

## Dependencies
- Includes `adreno_gpu.h`, which supplies GPU structs, chip ID formatting, family catalog declarations, and common Adreno helpers.
- Uses Linux platform-driver, OF, component framework, runtime PM, system sleep PM, DRM scheduler, OPP/interconnect, module parameter, and device logging APIs.
- Depends on external family gpulists and each selected `adreno_info->funcs` table for actual GPU construction/destruction and PM operations.

## Integration points
- Registered by DRM MSM module init via `adreno_register()` unless `no_gpu`/`skip_gpu` is set.
- The component bind path connects the GPU device to the DRM master and stores `priv->gpu_pdev` for later load and teardown.
- Runtime PM callbacks dispatch to `gpu->funcs->pm_resume()` and `pm_suspend()`.
- System suspend/resume coordinates with DRM scheduler queues and GPU retire events to avoid racing new submissions into forced suspend.
- Module parameters are consumed by other Adreno files for debug dumps, devcoredump debugbus inclusion, preemption policy, and ACD policy.

## Risks
- `adreno_bind()` uses a static `adreno_platform_config`, so multiple GPU instances would share config storage.
- Unknown or malformed device-tree chip IDs prevent binding; legacy fallback is supported but warns.
- Suspend waits only one second for active submissions; long-running or stuck work returns `-EBUSY` and restarts schedulers.
- Runtime PM load failure paths must keep PM reference counts balanced; edits to `adreno_load_gpu()` need careful unwinding.
- `skip_gpu` bypasses registration and detection entirely, so tests with module parameters can make the driver appear absent.

## Test/build signals
- Build validates external gpulist symbols, PM macros, and component/platform APIs.
- Probe logs should show recognized GPU chip IDs and no firmware-load or hardware-init failure messages.
- Device-tree coverage should include modern compatible parsing, hexadecimal compatible parsing, and legacy `qcom,chipid` fallback if still supported.
- Suspend/resume testing should verify scheduler stop/start behavior, runtime PM callback success, and no active-submit warning during runtime suspend.
