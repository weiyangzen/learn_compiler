# Research: sources/linux/include/video/imx-ipu-v3.h

## Purpose
`imx-ipu-v3.h` is the public subsystem interface for Freescale/NXP i.MX IPU v3 display, capture, DMA, conversion, deinterlacing, and color-space services. It exposes opaque handles, channel identifiers, format structures, and setup/control functions used by DRM, fbdev, V4L2, and platform integration code.

## Important APIs/Data Structures
Key enums include `ipuv3_type`, `ipu_csi_dest`, `ipu_rotate_mode`, `ipu_color_space`, `ipu_motion_sel`, `ipu_channel_irq`, and `ipu_ic_task`. Channel IDs define all IDMAC and pseudo-link channels. `struct ipu_di_signal_cfg` describes display interface polarity, videomode, bus format, sync relationship, clock flags, and pins. `struct ipu_rgb` and `struct ipu_image` describe CPMEM pixel/channel setup. `struct ipu_ic_colorspace`, `struct ipu_ic_csc_params`, and `struct ipu_ic_csc` describe image-converter color-space conversion. Public APIs cover IRQ mapping, common muxing/dump operations, IDMAC get/put/enable/buffer/link control, CPMEM programming, DC/DI/DMFC/DP/PRG setup, CSI setup, IC setup, VDI setup, SMFC setup, color-space conversion helpers, rotation conversion, and `struct ipu_client_platformdata`.

## Control Flow
Consumers acquire opaque units with `*_get()` calls, configure them, enable data flow, then disable and `*_put()` them. Display flow typically configures CPMEM for an IDMAC channel, sets DMFC/DC/DI/DP parameters, enables channels and the display path, then handles EOF or sync IRQs. Capture flow configures CSI, optional SMFC or IC destination, window/downsize/datatype/skip parameters, then enables CSI and channel flow. Image conversion flow configures IC task/CPCMEM channels and may use the higher-level image-convert header. Deinterlacing routes CSI/memory channels through VDI with motion and field-order settings. PRG helpers conditionally configure modifier-aware prefetch/resolve channels.

## Dependencies
The header includes Linux core types, V4L2, bitmap, fb, OF, DRM color management, V4L2 mediabus, and `video/videomode.h`. It relies on opaque IPU implementation types declared here and defined elsewhere.

## Integration Points
Integration points are broad: DRM planes and CRTC paths use DC/DI/DMFC/DP/PRG; V4L2 capture uses CSI/SMFC/VDI/IC; framebuffer or memory clients use IDMAC and CPMEM; device-tree/platform code uses `ipu_client_platformdata` and OF nodes. The `IPU_PIX_FMT_GBR24` fourcc and color-space helpers bridge V4L2/DRM format naming to IPU hardware color-space setup.

## Risks
The API exposes many ordered resource lifetimes; missing `put()` or disabling out of order can leave hardware channels active. IDMAC channel numbers are hardware ABI values and include pseudo channels 6/7 for direct CSI-to-VDI linking, so treating all constants as real DMA channels is unsafe. Rotation modes are bit-coded; only modes with `IPU_ROT_BIT_90` require IRT. Color-space conversion requires consistent encoding, quantization, and RGB/YUV classification or output colors can be wrong.

## Test/Build Signals
Build signals are successful compilation of IPU DRM/V4L2 clients against all opaque types and prototypes. Runtime signals include stable display enable/disable, EOF/VSYNC IRQ mapping, correct buffer switching, successful CSI capture, IC conversions with expected dimensions/colors, PRG modifier acceptance/rejection, and clean resource teardown.
