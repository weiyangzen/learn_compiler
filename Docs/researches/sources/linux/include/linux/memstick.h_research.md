# Research: sources/linux/include/linux/memstick.h

## Purpose
Declares the Sony MemoryStick core protocol, device, host, request, and driver interfaces. It defines register layouts, TPC commands, MemoryStick/MemoryStick Pro commands, identification classes, and host-driver operations.

## Important APIs/Data Structures
- Register structs model legacy and Pro status, ID, parameter, extra data, IO info/function/command, and aggregate register maps.
- `enum memstick_tpc`, `enum memstick_command`, and `enum memstick_param` name transport protocol commands, card commands, and host parameters.
- `struct memstick_device_id` describes match flags and type/category/class IDs.
- `struct memstick_request` carries TPC, data direction/length, scatterlist, int register, error, and need-card-int state.
- `struct memstick_dev`, `struct memstick_host`, and `struct memstick_driver` model cards, controllers, and function drivers.
- APIs register/unregister drivers and hosts, detect change, suspend/resume hosts, initialize requests, advance/new requests, set read/write address, and get/set private data.

## Control Flow
A host controller allocates and adds a `memstick_host`, detects cards, and services queued `memstick_request` objects through its request callback. Card/function drivers match on IDs, initialize requests for TPC transfers, and use helper APIs to progress command sequences. Suspend/resume and detect-change coordinate card lifecycle.

## Dependencies
Uses Linux device model, scatterlists, workqueues, completion or request sequencing primitives through include context, and MemoryStick protocol constants.

## Integration Points
Connects MemoryStick host controller drivers, card/function drivers, storage protocols, and the Linux driver model. Scatterlist request support integrates with block/storage style data movement.

## Risks
Protocol constants are hardware ABI; wrong TPC or register layout handling can corrupt card state. Request state (`need_card_int`, errors, INT flags) must be advanced carefully. Host capability flags must match electrical/interface support such as parallel 4/8-bit modes.

## Test/Build Signals
Build signals include MemoryStick core, host, and card drivers. Runtime validation should cover card detection, driver matching, request initialization, read/write command sequences, interrupt/status handling, parallel mode switching, suspend/resume, and host removal cleanup.
