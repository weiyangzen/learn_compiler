# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_ioc.c

## Purpose
`bfa_ioc.c` implements the BNA IOC core. It manages firmware boot, IOC and port-function state machines, hardware semaphores, mailbox transport, heartbeat monitoring, firmware-version comparison, flash image access, adapter attribute reporting, debug trace capture, and asynchronous flash partition operations.

## Important APIs/data structures
- Public lifecycle APIs include `bfa_nw_ioc_attach`, `bfa_nw_ioc_detach`, `bfa_nw_ioc_pci_init`, `bfa_nw_ioc_meminfo`, `bfa_nw_ioc_mem_claim`, `bfa_nw_ioc_enable`, and `bfa_nw_ioc_disable`.
- Public event/ISR APIs include `bfa_nw_ioc_mbox_isr`, `bfa_nw_ioc_error_isr`, `bfa_nw_ioc_timeout`, `bfa_nw_ioc_hb_check`, `bfa_nw_iocpf_timeout`, and `bfa_nw_iocpf_sem_timeout`.
- Public helpers include IOC state checks, notification registration, semaphore get/release, firmware version get/compare, MAC extraction, debug trace/save retrieval, and firmware-signature invalidation.
- Mailbox structures from `bfa_ioc.h` are implemented with a pending command list and per-message-class ISR callbacks.
- Flash support uses `struct bfa_flash`, DMA staging buffers, BFI flash mailbox requests/responses, and callbacks.
- Two FSM families are central: IOC state (`uninit`, `reset`, `enabling`, `getattr`, `op`, `fail`, `disabling`, `disabled`, etc.) and IOCPF state for firmware ownership/boot/sync/failure handling.

## Control flow
Attach initializes mailbox state, notification list, IOC callbacks, and the IOC FSM. PCI init records device identity, selects CT or CT2 hardware interfaces, maps ports, and initializes register pointers. Enable sends events into the IOC FSM, which delegates firmware ownership and boot work to IOCPF. Firmware boot initializes PLL/LMEM, selects flash or driver firmware based on version comparison, downloads firmware into SMEM when needed, sets boot metadata, and starts the LPU.

Mailbox send writes request words to host-to-firmware mailbox registers and triggers firmware. `bfa_nw_ioc_mbox_queue` either sends immediately or queues until the mailbox is free. `bfa_nw_ioc_mbox_isr` reads firmware-to-host messages, routes IOC class messages to the IOC ISR, routes other message classes to registered handlers, polls pending sends, and checks LPU read status. Heartbeat monitoring periodically compares the firmware heartbeat register and triggers recovery when it stops changing.

Failure flow stops firmware, flushes mailbox commands, notifies the driver and registered modules, captures firmware trace if configured, and either enters failed state or attempts auto-recovery. Flash operations validate IOC state and request length, stage transfers through a DMA buffer, segment long reads/writes, and complete via mailbox response callbacks.

## Dependencies
The file depends on `bfa_ioc.h`, `bfi_reg.h`, firmware-image accessors from `cna_fwimg.c`, CT/CT2 hardware hooks from `bfa_ioc_ct.c`, BFI mailbox/register definitions, Linux timers/lists/MMIO, endian conversion, PCI IDs, and BFA status/adapter/manufacturing definitions.

## Integration points
This is the shared firmware-control layer for the BNA module. `bnad` and BNA core code use its lifecycle callbacks to bring the adapter online/offline. `bfa_cee.c`, flash users, and message queue code register mailbox handlers and IOC notifications. Hardware-specific code supplies `struct bfa_ioc_hwif` operations for register layout, firmware lock/sync, and ASIC-specific reset/power handling.

## Risks
State-machine correctness is critical; unexpected events call fault paths or `BUG_ON`. Mailbox queueing requires caller serialization and can drop pending command callbacks on flush. Firmware version and flash-image decisions affect whether driver or flash firmware boots. Several operations rely on MMIO register ordering, endian conversions, and hardware semaphores. Flash update rejects manufacturing partition writes and 4-byte-misaligned lengths, but callers still need to avoid invalid partition/offset combinations.

## Test/build signals
Build signals include clean linkage with `bfa_ioc_ct.o`, `bfa_msgq.o`, `bfa_cee.o`, and `cna_fwimg.o`. Runtime signals include successful IOC enable callback, firmware heartbeat updates, GETATTR completion and adapter attribute population, mailbox routing for non-IOC classes, IOC disable callback, recovery after heartbeat failure, debug trace retrieval after failure, and flash query/read/update callbacks returning expected `enum bfa_status` values.
