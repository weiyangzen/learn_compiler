# Research: sources/linux/drivers/macintosh/adb-iop.c

## Purpose
This file implements the Apple Desktop Bus transport for classic Macintosh systems whose ADB controller is accessed through the I/O Processor (IOP).

## Important APIs/Data Structures
The exported integration object is `struct adb_driver adb_iop_driver`, with callbacks for probe, init, send_request, autopoll, poll, and reset_bus. State includes `current_req`, `last_req`, `autopoll_devs`, `autopoll_addr`, and `enum adb_iop_state` (`idle`, `sending`, `awaiting_reply`). IOP messages use `struct adb_iopmsg`.

## Control Flow
Probe checks `iop_ism_present`. Init registers an IOP listener. Requests are queued by `adb_iop_write()` and sent by `adb_iop_start()`, which strips the ADB packet marker and sends an IOP message. `adb_iop_complete()` marks the request as awaiting reply after transmission, and `adb_iop_listen()` handles explicit replies or autopoll packets, completes requests, and forwards autopoll input to the ADB core. Autopoll sends a set-autopoll message and updates the current poll address on completion.

## Dependencies
It depends on classic Mac IOP APIs (`iop_send_message`, `iop_listen`, `iop_complete_message`, `iop_ism_irq_poll`), ADB core APIs (`adb_request`, `adb_input`), unaligned access helpers, and interrupt disabling around queue state.

## Integration Points
`adb.c` includes `adb_iop_driver` in its controller list when `CONFIG_ADB_IOP` is enabled. The IOP driver is selected only on Mac systems with IOP ISM hardware.

## Risks
Request queue state is protected by local IRQ disabling rather than a higher-level lock, so callbacks must stay in the expected interrupt context. Autopoll talk responses can be unsolicited and must not complete the wrong explicit request. Synchronous requests spin by polling IOP IRQs until completion.

## Test/Build Signals
Build requires `CONFIG_ADB_IOP`. Runtime signals include ADB controller selection as `ISM IOP`, successful IOP listener registration, bus reset completion, and ADB input packets flowing from autopoll responses.
