# Research: sources/linux/drivers/staging/media/tegra-video/csi.c

## Purpose
Implements the Tegra CSI V4L2 subdevice layer, including channel allocation from device tree or TPG mode, media-pad operations for TPG formats, MIPI pad calibration sequencing, streaming control, runtime PM, and host1x client registration.

## Important APIs/Data Structures
Key external APIs are `tegra_channel_get_remote_csi_subdev()`, `tegra_csi_error_recover()`, and `tegra_csi_calc_settle_time()`. Internal V4L2 ops include `.s_stream`, `.enum_mbus_code`, `.enum_frame_size`, `.enum_frame_interval`, `.get_fmt`, `.set_fmt`, and frame-interval accessors. The platform driver is exported as `tegra_csi_driver`.

## Control Flow
Probe maps registers, gets SoC match data, clocks, regulator, PM domain, optional MIPI provider, and registers as a host1x client. Host1x init allocates CSI channels from DT or TPG, initializes each subdev/media entity, and registers async subdevs for non-TPG. Stream-on resumes runtime PM, enables MIPI pads/calibration, starts CSI hardware through SoC ops, starts the remote source when present, and finishes calibration; stream-off stops the remote source, CSI hardware, MIPI pads, and runtime PM.

## Dependencies
Depends on host1x, runtime PM, clocks, regulators, OF graph parsing, V4L2 fwnode/subdev/media APIs, Tegra MIPI calibration APIs, and SoC ops from `csi.h`/SoC files.

## Integration Points
CSI subdevices bridge sensors or internal TPG outputs to VI video channels. `v4l2_set_subdev_hostdata()` links CSI subdevs back to `tegra_vi_channel`, and SoC ops in `tegra20.c`/`tegra210.c` perform the actual register programming.

## Risks
Lane validation is strict and rejects non-power-of-two or invalid gang configurations. MIPI calibration ordering is subtle because calibration is started before sensor stream-on and completed after it. Error paths must disable MIPI and runtime PM correctly. TPG mode bypasses normal MIPI/device-tree source behavior.

## Test/Build Signals
Important runtime logs include failed runtime PM, MIPI enable/calibration failures, invalid port/data-lanes, failed media entity or async subdev registration, missing PM domain, clock/regulator acquisition failures, and host1x registration failures.
