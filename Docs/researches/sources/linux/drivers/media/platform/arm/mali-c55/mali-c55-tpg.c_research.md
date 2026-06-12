# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-tpg.c

## Purpose
`mali-c55-tpg.c` implements the Mali-C55 internal test pattern generator subdevice. It provides a sensor-like media source for operation without an external sensor, controls test pattern mode and timing, negotiates source formats, and programs TPG-related registers during streaming.

## Important APIs/Data Structures
- Constants define the single source pad, fixed horizontal blanking, default/min/max vertical blanking, and fixed pixel rate.
- `mali_c55_tpg_test_pattern_menu[]` lists supported pattern control names.
- `mali_c55_tpg_mbus_codes[]` allows raw Bayer 20-bit and RGB 20-bit media-bus output.
- Control operations handle `V4L2_CID_TEST_PATTERN`, `V4L2_CID_VBLANK`, read-only hblank, and read-only pixel rate.
- Registration helpers are `mali_c55_register_tpg()` and `mali_c55_unregister_tpg()`.

## Control Flow
State initialization sets a default 1920x1080 raw Bayer source format. Set-format validates the requested media-bus code, clamps dimensions to Mali-C55 limits, and updates the vblank control range for active formats. Control writes use runtime PM if the hardware is already active: test pattern type is written to the config context and vblank to global blanking.

On enable-streams, the TPG configures fixed hblank, multi-video generation, RGB/raw pattern format, applies controls, enables the test pattern bit in config space, and enables global video generation. Disable clears the pattern and generator enable bits. Registration creates a source-pad V4L2 subdev, initializes controls, registers it, and writes bright default RGB background values.

## Dependencies
The file depends on V4L2 subdev/control/event helpers, media entity helpers, runtime PM, minmax/string helpers, and Mali-C55 register/context APIs.

## Integration Points
- Core links the TPG source to the ISP video sink; by default an external sensor link may also exist and userspace can choose graph routing.
- ISP enable-streams starts whichever remote source is connected, including this TPG.
- TPG writes config-space registers that are later copied into active ping/pong config by core/params flow.

## Risks
- The core ops variable is named `mali_c55_isp_core_ops` inside the TPG file; it functions locally but can confuse maintenance.
- Vblank computation divides by horizontal timing and frame dimensions; existing clamps prevent zero dimensions.
- Control writes are skipped if runtime PM says the device is not in use, so control values rely on later handler setup during stream start.
- The TPG is modeled as `MEDIA_ENT_F_CAM_SENSOR`, which is practical for graph behavior but is not an external sensor.

## Test/Build Signals
No build was run for this report. Runtime tests should verify TPG format enumeration, active format changes, vblank range updates, test-pattern control changes before and during streaming, stream enable/disable register effects, and graph switching between TPG and external sensor inputs.
