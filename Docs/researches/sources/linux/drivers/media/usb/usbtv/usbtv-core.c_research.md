# Research: sources/linux/drivers/media/usb/usbtv/usbtv-core.c

## Purpose
This file is the USB driver core for the Fushicai USBTV007 audio-video grabber. It binds supported USB IDs, validates the expected interface layout, creates the shared device state, initializes video and audio subcomponents, and tears them down on disconnect.

## Important APIs/data structures
`usbtv_set_regs()` is the common vendor-control helper used by audio and video to write device registers. `usbtv_probe()` and `usbtv_disconnect()` are the USB core entry points. `usbtv_id_table` lists supported device IDs, and `usbtv_usb_driver` wires the driver into `module_usb_driver()`. The shared state is `struct usbtv` from `usbtv.h`.

## Control flow
Probe first checks that the interface exposes two alternate settings and that alternate setting 1 has four endpoints. It derives the isochronous packet size from endpoint 0 of alternate setting 1, allocates `struct usbtv`, stores USB/device pointers, saves `iso_size`, and binds the object with `usb_set_intfdata()`. It then initializes video and audio. On success it takes an extra V4L2 device reference so the shared object survives until userspace closes outstanding video handles. On failure it unwinds video/audio initialization and clears interface data. Disconnect clears interface data, frees ALSA and V4L2 integration, nulls `udev`, and drops the V4L2 reference that eventually releases the object.

## Dependencies
The file depends on Linux USB core, V4L2 device reference counting, and local USBTV video/audio helpers declared in `usbtv.h`. `usbtv_set_regs()` uses `usb_control_msg()` with vendor-device OUT requests and the USBTV request/register constants.

## Integration points
This is the entry point for the whole USBTV module. It integrates USB matching with the V4L2 video node implemented in `usbtv-video.c` and the ALSA capture device implemented in `usbtv-audio.c`. Its lifetime model is tied to `v4l2_device_get()`/`v4l2_device_put()` and the `usbtv_release()` callback in the video file.

## Risks
The interface validation is intentionally narrow and may reject compatible devices with slightly different descriptors. Probe uses the first endpoint in alternate setting 1 to compute video isochronous packet size, so descriptor ordering matters. Disconnect sets `udev` to NULL after freeing subdevices; code paths that run concurrently must check that field before queuing I/O. The register helper stops on the first failed control transfer, so partial hardware programming is possible.

## Test/build signals
Build signals are module compilation and USB device table generation. Runtime signals include binding one of the three USB IDs, logging the grabber name during probe, registration of both video and audio devices, clean failure unwind when audio initialization fails, and disconnect without use-after-free while V4L2 file handles remain open.
