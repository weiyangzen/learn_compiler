# Research: sources/linux/include/linux/mfd/iqs62x.h

## Purpose
This header defines the shared core descriptors, event model, product IDs, and runtime state for Azoteq IQS620A/621/622/624/625 multi-function sensor devices.

## Important APIs/Data Structures
Product and hardware IDs distinguish IQS62x variants. Event constants define key/switch/system event counts and event payload size. `enum iqs62x_ui_sel`, `enum iqs62x_event_reg`, and `enum iqs62x_event_flag` describe UI selection, event-register sources, and logical events. `struct iqs62x_event_data` holds UI/ALS/IR/interval event data. `struct iqs62x_event_desc` maps logical events to register/mask/value checks. `struct iqs62x_dev_desc` describes a variant's MFD cells, product/SW number, calibration registers, masks/settings, firmware name, and event-register layout. `struct iqs62x_core` stores the active descriptor, I2C client, regmap, notifier head, firmware block list, completions, UI selection, event cache, and revision numbers. `iqs62x_events` is the shared event descriptor table.

## Control Flow
The core identifies the device variant, loads calibration/firmware metadata, registers child devices, reads event payloads, updates `event_cache`, and notifies consumers through a blocking notifier. Completions track ATI and firmware operations.

## Dependencies
It depends on I2C, regmap, MFD cell, notifier, list, and completion types from including code. The header itself only declares descriptors and shared state.

## Integration Points
Input, sensor, hall, ALS/IR, and other IQS62x child drivers consume events through the core notifier and use descriptor metadata selected by product ID.

## Risks
Variant descriptors must match the silicon; wrong masks or event register arrays can report false key/hall/ALS events. Blocking notifiers can sleep, so call context matters. Firmware and ATI completions must be completed on all error paths to avoid probe or resume hangs.

## Test/Build Signals
Build signal is compilation of IQS62x MFD and children. Runtime signals include correct product/hardware detection, subdevice registration, firmware/calibration completion, notifier events for prox/hall/wheel/system flags, and stable event-cache behavior.
