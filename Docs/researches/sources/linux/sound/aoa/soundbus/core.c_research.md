# Research: sources/linux/sound/aoa/soundbus/core.c

## Purpose
Implements the generic Apple Soundbus bus type, device registration, driver registration, uevent metadata, and driver callbacks.

## Important APIs/Data Structures
Exports `soundbus_dev_get()`, `soundbus_dev_put()`, `soundbus_add_one()`, `soundbus_remove_one()`, `soundbus_register_driver()`, and `soundbus_unregister_driver()`. Defines `soundbus_bus_type` with probe, remove, shutdown, and uevent operations.

## Control Flow
Soundbus devices are initialized and added to the custom bus. Driver registration binds `soundbus_driver` callbacks into the Linux driver core. Probe calls driver `probe`, remove/shutdown call corresponding callbacks, and uevent emits modalias/name/type metadata.

## Dependencies
Depends on Linux driver core, module infrastructure, and soundbus public structures from the AOA tree.

## Integration Points
Used by layout fabric as a `soundbus_driver` consumer and by I2S bus code as a soundbus device producer.

## Risks
Device reference handling is explicit; add/remove must balance `get_device()`/`put_device()` behavior. Uevent formatting controls module autoload matching.

## Test/Build Signals
Runtime signals include `aoa-soundbus` bus registration, modalias uevents, successful driver probe/remove, and clean bus unregister at module exit.
