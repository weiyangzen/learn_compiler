# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_v4l2.c

## Purpose
Implements the AtomISP PCI/V4L2 driver entry point: probe/remove, firmware loading, runtime/system power management, CSI lane setup, media graph registration, and video-node registration.

## Important APIs/Data Structures
Exports `atomisp_video_init()`, `atomisp_video_unregister()`, `atomisp_load_firmware()`, `atomisp_csi_lane_config()`, `atomisp_register_device_nodes()`, `atomisp_power_on()`, and `atomisp_power_off()`. Important state is `atomisp_device`, DFS config/rules, saved PCI/IUNIT registers, V4L2/media device state, and firmware pointers.

## Control Flow
PCI probe selects hardware revision and DFS/HPLL settings, loads firmware, enables PCI/MMIO/MSI, initializes CSS/MIPI/subdevices, registers media entities, requests IRQs, loads firmware into CSS, enables runtime PM, and registers the async notifier. Power off uninitializes CSS, clears pending interrupts, saves PCI state, disables CSI ports, and powers down IUNIT through IOSF. Resume/power on reverses this and may recreate CSS streams.

## Dependencies
Uses Linux PCI, PM runtime/domain, PM QoS, DMI, IRQ, firmware, V4L2/media graph, IOSF MBI, AtomISP command/fops/ioctl/internal/CSS/HMM helpers, and `atomisp_trace_event.h`.

## Integration Points
Bridges kernel PCI binding to V4L2 device nodes, media controller topology, sensor subdevs, CSI2 bridge parsing, CSS firmware/runtime, IRQ handling, and power management.

## Risks
Power sequencing is hardware-specific and includes multiple workarounds; wrong ordering can hang IUNIT or lose MIPI packets. Probe has many cleanup paths. Missing firmware enters PM-only mode, so feature availability depends on firmware presence. CSI lane matching rejects unsupported sensor lane combinations.

## Test/Build Signals
Build validates driver registration and cross-file symbols. Runtime signals include successful PCI probe, firmware version check, `/dev/video*` and media graph creation, async notifier registration, working runtime suspend/resume, interrupt delivery, and streaming without CSI or CSS errors.
