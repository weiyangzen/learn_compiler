# Research: sources/linux/include/media/media-dev-allocator.h

## Purpose
Declares a global ref-counted media_device allocator for USB media devices shared by multiple drivers.

## Important APIs/Data Structures
- media_device_usb_allocate() allocates/initializes a media_device for a usb_device when media controller and USB are enabled.
- media_device_delete() drops the shared media_device reference.
- When CONFIG_MEDIA_CONTROLLER or USB support is absent, allocate returns NULL and delete is a no-op.

## Control Flow
USB component drivers request a shared media_device using module/owner identity, then call delete when done; the allocator manages a global list and kref lifecycle in its implementation.

## Dependencies
- struct usb_device forward declaration.
- CONFIG_MEDIA_CONTROLLER and CONFIG_USB gates.
- media_device and module types from including context.

## Integration Points
- Used by USB video/radio/DVB composite devices whose functions share one media graph.

## Risks
- Callers must handle NULL from the stub or allocation failure.
- module_name/owner must be consistent across allocate/delete or reference tracking can become confusing.
- Shared graph lifetime depends on balanced delete calls.

## Test/Build Signals
Build with enabled and disabled configs. Runtime signals include shared media device reuse across USB function drivers and final release after the last delete.
