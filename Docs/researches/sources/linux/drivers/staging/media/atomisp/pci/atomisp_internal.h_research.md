# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_internal.h

## Purpose
This header defines the core private AtomISP device state and common constants shared across the PCI driver. It centralizes hardware IDs, resolution limits, queue depths, timeout values, DFS mode identifiers, saved register state, input-subdevice descriptors, and the main `struct atomisp_device`.

## Important APIs/Data Structures
`struct atomisp_input_subdev` describes one camera input: AtomISP camera port, media-bus code, binning/crop support, power state, sensor/sensor-ISP/CSI subdev pointers, remote source pointer, active/native rectangles, and try-state storage.

`enum atomisp_dfs_mode` defines AUTO, LOW, and MAX frequency-scaling modes. `struct atomisp_regs` stores PCI config and I-unit PHY register snapshots used around reset/suspend/recovery. `struct atomisp_device` is the central driver object, embedding V4L2/media devices, the single AtomISP subdevice, async notifier, MMU/BAR/firmware state, PM state, CSI-2 ports, global mutex/spinlock, sensor lane/subdev/input arrays, saved registers, CSS environment, fatal-error/recovery state, DFS config, clock state, and CSS initialization flag.

Macros define hardware revision checks, PCI IDs, min/max dimensions, queue depths, metadata/stat queue depths, timeout durations, sensor-ISP pad constants, and helper `v4l2_dev_to_atomisp_device`.

## Control Flow
The header itself does not execute logic, but its fields structure the driver lifecycle: probe allocates/fills `atomisp_device`, CSI-2 and ISP subdevices populate media entities, async firmware parsing fills sensor arrays, open/streaming paths serialize through `isp->mutex`, CSS setup uses `css_env`, stream state lives under `asd`, and reset/recovery uses `saved_regs` plus `assert_recovery_work`.

## Dependencies
It depends on AtomISP platform headers, Linux firmware, PM QoS, IDR, media device, V4L2 async/subdev, CSS type headers, CSI-2 and AtomISP subdevice headers, compatibility headers, GP device and IRQ headers, and vmalloc.

## Integration Points
Nearly every listed C file includes this header. `atomisp_csi2_bridge.c` fills notifier, sensor-subdev, and lane fields. `atomisp_csi2.c` uses CSI port arrays. `atomisp_fops.c` and `atomisp_ioctl.c` rely on mutexes, input state, fatal error flags, and PM/CSS state. `atomisp_compat_css20.c` reads CSS environment and hardware base pointers.

## Risks
The file defines global invariants: only `ATOM_ISP_MAX_INPUTS` inputs, one primary `atomisp_sub_device`, queue depths of three toward CSS, and mutex serialization for CSS API calls. Changing these constants or layouts affects the entire driver. Some fields are protected by different locks (`isp->mutex`, `isp->lock`, subdevice spinlocks), so users must respect the documented lock purpose.

## Test/Build Signals
Build success validates type visibility and include ordering across the driver. Runtime signals include successful probe, media-device registration, async sensor binding, stream-on/off under `isp->mutex`, reset/recovery using saved registers, and stable access to global `atomisp_dev`.
