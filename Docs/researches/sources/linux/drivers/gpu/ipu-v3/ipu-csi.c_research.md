# Research: sources/linux/drivers/gpu/ipu-v3/ipu-csi.c

## Purpose
This file implements the IPUv3 Camera Sensor Interface blocks. It translates V4L2 media-bus descriptions into CSI register settings, configures parallel, BT.656/BT.1120, and MIPI CSI-2 input modes, controls crop/downsize/destination registers, manages CSI ownership, and exposes enable/disable and debug helpers.

## Important APIs/Data Structures
- `struct ipu_csi` stores the CSI MMIO base, id, module-enable mask, IPU clock pointer, lock, in-use flag, and owning `ipu_soc`.
- `struct ipu_csi_bus_config` is the internal representation of data width, clock mode, polarities, data format, and MIPI datatype.
- Register and bit macros describe `CSI_SENS_CONF`, frame-size, active-window, CCIR code, MIPI datatype, and skip/downsize controls.
- Exported APIs include `ipu_csi_init_interface()`, `ipu_csi_set_window()`, `ipu_csi_set_downsize()`, `ipu_csi_set_mipi_datatype()`, `ipu_csi_set_skip_smfc()`, `ipu_csi_set_dest()`, `ipu_csi_enable()`, `ipu_csi_disable()`, `ipu_csi_get()`, `ipu_csi_put()`, and `ipu_csi_dump()`.

## Control Flow
`ipu_csi_init()` allocates and maps one CSI block, assigns module masks, and stores it in `ipu->csi_priv[id]`. Clients acquire a CSI with `ipu_csi_get()`, which rejects ids above 1 and returns `-EBUSY` if already in use.

Interface setup starts with `fill_csi_bus_cfg()`: `mbus_code_to_bus_cfg()` maps media-bus codes to IPU data formats, MIPI datatypes, and bus widths, then bus type selects gated clock, non-gated clock, BT.656, or BT.1120 modes and polarities. `ipu_csi_init_interface()` writes `CSI_SENS_CONF`, CCIR code registers, and sensor frame size. Interlaced BT.656 paths are restricted to 720x480 NTSC or 720x576 PAL and use `ipu_csi_set_bt_interlaced_codes()` for field code programming.

## Dependencies
The file depends on Linux export/module/I/O/clock/platform APIs, V4L2 media-bus types and frame formats, and IPUv3 private helpers. It uses `ipu_module_enable()` and `ipu_module_disable()` from `ipu-common.c`.

## Integration Points
CSI blocks feed either IDMAC/SMFC capture paths or IC/VDIC processing paths. `ipu_set_csi_src_mux()` in `ipu-common.c` selects MIPI CSI-2 versus parallel sources, while this file configures the CSI local bus protocol. Child platform devices created in `ipu-common.c` expose CSI0 and CSI1 clients using DMA channels `IPUV3_CHANNEL_CSI0` and `IPUV3_CHANNEL_CSI1`.

## Risks
- Unsupported media-bus codes or bus types return `-EINVAL`; clients must validate formats before streaming.
- BT.656 interlaced support is hard-coded to NTSC/PAL frame dimensions.
- MIPI datatype programming accepts virtual channels 0-3 only and depends on format-to-datatype mapping in this file.
- `ipu_csi_set_skip_smfc()` validates `max_ratio` and `id` but not the full width of `skip` beyond register masking.
- Empty `ipu_csi_exit()` means managed allocations are relied on for cleanup.

## Test/Build Signals
Build coverage comes through the IPUv3 core object. Runtime signals include successful CSI acquisition, correct `CSI_SENS_CONF`/frame-size values in `ipu_csi_dump()`, capture working for parallel/BT656/MIPI sources, no unsupported interlaced-mode errors for valid NTSC/PAL modes, and successful module enable/disable around streaming.
