# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/conn.c

## Purpose
Wraps NVIF connector object construction and hotplug event creation for Nouveau display code.

## Important APIs/data structures
Exports `nvif_conn_ctor()`, `nvif_conn_dtor()`, and `nvif_conn_event_ctor()`. Uses `struct nvif_conn`, `struct nvif_conn_v0`, `struct nvif_conn_event_v0`, and `struct nvif_event`.

## Control flow
Connector construction creates an `NVIF_CLASS_CONN` object under a display object, records the connector ID, and maps firmware/kernel connector type values to NVIF connector info enums. Event construction fills HPD event data and delegates to `nvif_event_ctor_()`.

## Dependencies
Depends on NVIF display/object/event helpers, connector UAPI class `if0011`, and NVIF logging macros.

## Integration points
Used by Nouveau display probing to represent physical connectors and register hotplug notifications.

## Risks
Unknown connector types fall through without an explicit error, leaving default info fields. Event `types` bits must match server-side connector event interpretation.

## Test/build signals
Runtime validation includes connector enumeration, HPD event delivery, and correct type mapping for VGA/TV/DVI/LVDS/HDMI/DP/eDP.
