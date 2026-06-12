# Research: sources/linux/drivers/soc/apple/rtkit.c

## Purpose
Implements the Apple RTKit coprocessor IPC protocol library. It handles mailbox framing, protocol negotiation, endpoint discovery/startup, shared-memory buffer requests, syslog/crashlog/ioreport/oslog system endpoints, power transitions, and client message dispatch.

## Important APIs/data structures
Exports `apple_rtkit_init()`, `devm_apple_rtkit_init()`, `apple_rtkit_boot()`, `apple_rtkit_shutdown()`, `apple_rtkit_poweroff()`, `apple_rtkit_idle()`, `apple_rtkit_quiesce()`, `apple_rtkit_wake()`, `apple_rtkit_reinit()`, `apple_rtkit_free()`, `apple_rtkit_send_message()`, `apple_rtkit_poll()`, `apple_rtkit_start_ep()`, `apple_rtkit_is_running()`, and `apple_rtkit_is_crashed()`. Main state is `struct apple_rtkit`; RX messages are deferred through `struct apple_rtkit_rx_work`.

## Control flow
Initialization gets and starts a mailbox, installs the RX callback, creates an ordered workqueue, and marks management endpoint present. Mailbox RX validates endpoint discovery, optionally lets clients handle early app-endpoint messages, then queues work. Management RX negotiates protocol version, records endpoint maps, starts system endpoints, and completes boot/power completions. Boot waits for endpoint map and IOP ACK, then sets AP power on. Shutdown/idle/quiesce/poweroff send AP and IOP power-state messages and often reinitialize mailbox-side state.

## Dependencies
Depends on Apple mailbox, public RTKit client ops and shared-memory structures, DMA barriers/coherent allocation, workqueues, completions, bitfields, and Linux device logging.

## Integration points
Client drivers create an RTKit instance with callbacks for shared-memory setup/destruction, crash notification, and received app-endpoint messages. System endpoints are handled internally; app endpoints start at `0x20`. Crashlog parsing integrates with `rtkit-crashlog.c`.

## Risks
Power state and boot completions have one-second timeouts, so slow firmware can fail boot or transition operations. Shared-memory setup is delegated to clients when IOVA is firmware-provided; incorrect client mapping can break logs or DMA. `apple_rtkit_send_message()` rejects app endpoint sends unless both AP and IOP state are ON, which client drivers must account for during wake/reinit.

## Test/build signals
Build requires `CONFIG_APPLE_RTKIT` and mailbox support. Runtime signals are RTKit protocol-version logs, endpoint discovery, successful power transitions, syslog messages, crash callbacks, and client endpoint traffic.
