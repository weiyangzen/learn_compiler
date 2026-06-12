# Research: sources/linux/drivers/slimbus/slimbus.h

## Purpose
Defines private SLIMbus core constants, packet helpers, state machines, and controller/stream data structures shared by SLIMbus core files and controller drivers.

## Important APIs/data structures
Important definitions include SLIMbus message type/code constants, header extraction macros, `struct slim_framer`, `struct slim_msg_txn`, transaction initializer macros, `enum slim_clk_state`, `struct slim_sched`, stream/channel/port state enums, `struct slim_channel`, `struct slim_port`, `struct slim_stream_runtime`, and `struct slim_controller`. It also declares core functions such as `slim_register_controller()`, `slim_do_transfer()`, `slim_msg_response()`, and TID allocation/free helpers.

## Control flow
This header does not execute code but defines how runtime control flows connect: controller callbacks implement transfer/address/stream/wakeup operations, stream state progresses through allocated/associated/defined/content-defined/active/removed, and transaction helpers identify when TID or element-code bytes must be present.

## Dependencies
Depends on Linux device, module, mutex, completion, and public `linux/slimbus.h` definitions. It is consumed by SLIMbus core implementation files and hardware drivers such as the Qualcomm NGD controller.

## Integration points
The `slim_controller` struct is the main integration contract between controller drivers and the SLIMbus framework. Stream APIs and controller-specific stream acceleration both operate on `struct slim_stream_runtime`.

## Risks
Because this is a private header, layout and semantic changes can break multiple in-tree SLIMbus users at once. Message constants encode protocol values; incorrect changes produce wire-level incompatibility. Duplicate `SLIM_CL_PER_SUPERFRAME` defines exist and should be kept consistent if touched.

## Test/build signals
Build signals are broad: any SLIMbus core or controller compile failure will usually surface header mistakes. Runtime validation comes from successful controller registration, transaction completion, stream setup, and clock-pause behavior.
