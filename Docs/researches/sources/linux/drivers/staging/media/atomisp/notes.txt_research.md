# Research: sources/linux/drivers/staging/media/atomisp/notes.txt

## Purpose
This note documents high-level atomisp architecture learned during cleanup. It explains that the ISP is a programmable DSP-like processor with no private memory, that main memory is mapped into an ISP address space through the ISP MMU, that HMM owns allocations and lookup by ISP virtual address, and that processing is built from firmware binaries rather than a fixed hardware pipeline.

## Important APIs and Data Structures
The note names `hmm_alloc()`, HMM buffer objects, ISP virtual addresses, `ia_css_binary_descr`, `ia_css_binary_find()`, `load_preview_binaries()`, and `camera_mipi_info`. It also highlights `v4l2_get_subdev_hostdata()` as the sensor-driver path to atomisp-managed MIPI metadata.

## Control Flow
Memory flow starts with HMM allocating main-memory-backed buffers and returning ISP virtual addresses; HMM later resolves those virtual addresses back to backing buffer objects. Pipeline flow starts by filling an `ia_css_binary_descr`, selecting firmware binaries with `ia_css_binary_find()`, and running one or more binaries that may combine multiple processing stages or outputs. Sensor metadata flow has drivers retrieving `camera_mipi_info` from subdev host data and optionally setting fields such as metadata dimensions or Bayer order.

## Dependencies
The note depends conceptually on the HMM/MMU interfaces, CSS binary selection, firmware binary contents, V4L2 subdev host data, and `camera_mipi_info` from atomisp platform headers. It is documentation only and has no compile-time dependencies.

## Integration Points
This file links the memory headers in this work item to the sensor/platform headers: sensor drivers provide CSI/MIPI metadata, atomisp core owns hostdata, HMM maps memory for ISP access, and CSS binary selection builds the active software pipeline. It also identifies preview-node behavior as an example where a preview binary, and optionally a scaler binary, form the processing path.

## Risks
The note is descriptive and can become stale as cleanup changes code paths. It references specific examples and firmware naming patterns rather than exhaustive behavior. Because the ISP pipeline is firmware-binary driven and can fold multiple processing steps into one binary, debugging can be non-obvious if one expects fixed hardware blocks.

## Test and Build Signals
There is no build signal because this is documentation. Useful validation signals are consistency with HMM allocation behavior, correct `camera_mipi_info` hostdata use in sensor drivers, expected binary selection for preview/video/capture scenarios, and observed behavior when digital zoom is enabled or disabled.
