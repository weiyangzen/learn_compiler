# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_conn.c

## Purpose
Implements virtual DRM connector support for the Xen frontend, including supported pixel formats, fixed-mode generation, and connection detection.

## Important APIs/Data Structures
`plane_formats` lists accepted DRM formats, including RGB565, RGB888, XRGB/ARGB variants, and YUYV. Public APIs are `xen_drm_front_conn_get_formats()` and `xen_drm_front_conn_init()`. Connector helper callbacks implement detection and mode enumeration.

## Control Flow
Initialization attaches helper functions, marks the connector connected, enables polling, and registers a virtual connector. Mode enumeration creates one preferred mode from the pipeline width/height with a 60 Hz pixel clock calculation. Detection reports disconnected if the DRM device has been unplugged or the pipeline flag is false.

## Dependencies
The file depends on DRM connector, atomic helper, fourcc, probe helper, and videomode conversion APIs. It uses pipeline state from `xen_drm_front.h`.

## Integration Points
KMS initialization calls this module when creating each simple display pipe. The format list is passed to `drm_simple_display_pipe_init()`.

## Risks
Only a single synthetic mode is exposed per connector, and timing fields other than active size default to zero before conversion. Connection state is controlled by driver error paths, not physical HPD.

## Test/Build Signals
Build depends on `VIDEOMODE_HELPERS` and DRM KMS helpers selected by Kconfig. Runtime signs are connector polling, one preferred mode per configured connector, and disconnection after backend failures or unplug.
