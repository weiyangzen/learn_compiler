# Research: sources/linux/include/media/media-device.h

## Purpose
Defines the top-level Media Controller device object, registration APIs, entity iteration helpers, link/request callbacks, and bus-info helpers.

## Important APIs/Data Structures
- struct media_entity_notify registers callbacks for newly registered entities.
- struct media_device_ops supplies link_notify and request allocation/validation/queue callbacks.
- struct media_device holds parent device, media devnode, identity strings, topology version, object lists, graph mutex, source enable/disable hooks, request accounting, debugfs, and IDs.
- media_device_init/register/unregister/cleanup manage lifecycle; media_device_register_entity/unregister_entity manage graph entities; notify registration APIs manage entity callbacks.
- media_device_for_each_* macros iterate entities, interfaces, pads, and links.
- media_device_pci_init(), media_device_usb_init(), and media_set_bus_info() initialize bus identity.

## Control Flow
Drivers initialize a media_device, register entities and links, then register the device node. Graph changes are protected by graph_mutex and bump topology state in implementation. Link notifications bracket link state changes; request callbacks validate and queue media requests under req_queue_mutex.

## Dependencies
- linux atomic/list/mutex/pci/platform_device
- media/media-devnode.h and media/media-entity.h
- CONFIG_MEDIA_CONTROLLER gates real implementations versus stubs.

## Integration Points
- Central object for media-controller graphs exposed through /dev/media*.
- Coordinates media requests with media-request.h and entity topology with media-entity.h.
- PCI/USB/platform helpers align userspace-visible bus_info with physical devices.

## Risks
- Unregistering a never-registered media_device is documented unsafe, while unregistering an initialized unregistered one is safe only for media_device_unregister().
- Drivers must set dev and model before registration.
- The no-CONFIG_MEDIA_CONTROLLER stubs return success for many operations, so callers must not assume a graph exists in those builds.
- Request queue ordering matters: buffers must be queued after dependent objects.

## Test/Build Signals
Build with CONFIG_MEDIA_CONTROLLER on/off. Runtime signals include /dev/media node creation, correct MEDIA_IOC_DEVICE_INFO, entity/link topology enumeration, link_notify behavior, request allocation/queueing, and clean unregister.
