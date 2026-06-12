# Research: sources/linux/include/linux/hsi/hsi.h

## Purpose
This header defines the High Speed Synchronous Serial Interface core: controller, port, client, driver, configuration, message, event, and transfer APIs.

## Important APIs/Data Structures
Key structures are `hsi_channel`, `hsi_config`, `hsi_board_info`, `hsi_client`, `hsi_client_driver`, `hsi_msg`, `hsi_port`, and `hsi_controller`. APIs cover board info registration, client driver registration, message allocation/free, event registration, port claim/release, controller allocation/register/unregister, client creation/removal, DT client addition, async transfers, channel lookup, setup/flush, read/write helpers, and TX start/stop.

## Control Flow
Controllers register ports, board info or DT creates clients, client drivers bind, claim a port, configure it, submit `hsi_msg` scatter-gather transfers asynchronously, receive completion callbacks, and handle port events through notifiers.

## Dependencies
It includes device, mutex, scatterlist, list, module, and notifier headers.

## Integration Points
HSI controller drivers, modem/client protocol drivers, board files, and device tree enumeration use this as the common bus contract.

## Risks
Clients must claim ports before setup/flush/TX operations. Shared-port configurations require compatible settings across clients. Completion/destructor ownership for messages must be clear during flush and error paths.

## Test/Build Signals
Build HSI core, boardinfo, OF, controllers, and clients. Runtime tests should cover controller registration, client binding, async read/write, port sharing, event notification, flush, and removal with pending messages.
