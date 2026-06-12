# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/uconn.c

## Purpose
Implements the user object for a display connector, translating kernel connector state and hotplug sources into the NVIF connector ABI. It exposes connector creation, connector type reporting, and connector event subscription for GSP, AUX, and GPIO-backed hotplug paths.

## Important APIs and Data Structures
Main routines are `nvkm_uconn_new`, `nvkm_uconn_uevent`, `nvkm_uconn_dtor`, and event adapters `nvkm_uconn_uevent_gsp`, `nvkm_uconn_uevent_aux`, and `nvkm_uconn_uevent_gpio`. The object uses `struct nvkm_conn`, `struct nvkm_outp`, `struct nvkm_disp`, `struct nvkm_object`, `struct nvkm_uevent`, `union nvif_conn_args`, and `union nvif_conn_event_args`. Connector type mapping bridges DCB connector constants to `NVIF_CONN_V0_*` values.

## Control Flow
Creation validates the ABI version, looks up the requested connector ID in `disp->conns`, and under `disp->client.lock` installs the connector's single user object if it is not already busy. It then maps DCB connector types to NVIF VGA, TV, DVI, LVDS, DP, eDP, HDMI, or UNKNOWN type values. Event setup validates arguments, finds an output attached to the connector, then chooses a GSP display event, DP AUX/I2C event, or GPIO HPD event source and translates event bits before calling `nvkm_uevent_add`.

## Dependencies
It depends on `conn.h`, `outp.h`, client/event core helpers, GPIO and I2C subdevices, DCB connector definitions, `NVKM_DPYID_*`, `NVKM_I2C_*`, `NVKM_GPIO_*`, and the `if0011` NVIF connector ABI. It also depends on the display object's `rm.client.gsp` state to decide whether firmware-managed display events are in use.

## Integration Points
This object is exposed by `nvkm_udisp_sclass` as `NVIF_CLASS_CONN`. It integrates connector lists with output lists by matching `outp->info.connector` to `conn->index`, and it gives userspace a stable connector handle for DRM hotplug and DP IRQ propagation. The destructor clears `conn->object.func` under the display client lock so a later user object can be created.

## Risks
Event routing can fail if no output is associated with the connector, if a DP IRQ is requested through a GPIO path that only supports plug/unplug, or if the connector has no HPD line outside GSP mode. The single-object guard means concurrent connector users receive `-EBUSY`. The DMS59 DP helper is a special-case allowance and may hide unsupported DP IRQ behavior for bridge chips noted by the TODO.

## Test and Build Signals
Build signals are successful compilation against NVIF `if0011`, GPIO, I2C, and display connector structures. Runtime signals are correct connector masks from `udisp.c`, expected connector type values in userspace, hotplug events delivered through the selected backend, and clean object destruction without stale `conn->object.func` pointers.
