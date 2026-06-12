# Research: sources/linux/drivers/scsi/bfa/bfa_ioc.h

## Purpose
`bfa_ioc.h` is the central interface contract for the BFA IOC layer and several IOC-adjacent service modules. It defines timer, memory, DMA, PCI, mailbox, IOC state-machine, hardware-abstraction, notification, and firmware-image interfaces used by the QLogic/Brocade Fibre Channel driver. The header also exposes public attach, enable, disable, boot, debug, stats, firmware, and adapter-attribute APIs that implementation files and higher BFA modules use to manage the adapter controller.

## Important APIs/Data Structures
- `struct bfa_timer_s` and `struct bfa_timer_mod_s` model BFA software timers, with `bfa_timer_beat()`, `bfa_timer_begin()`, and `bfa_timer_stop()` as the timer API.
- `struct bfa_mem_dma_s`, `struct bfa_mem_kva_s`, and `struct bfa_meminfo_s` describe DMA and kernel-virtual allocation segments; inline setup helpers enqueue non-empty segment requests.
- `struct bfa_dma_s`, `bfa_dma_be_addr_set()`, and `__bfa_alen_set()` provide the common physical-address format required by firmware mailbox messages.
- `struct bfa_ioc_regs_s` stores all mapped register pointers used by the IOC core and ASIC-specific backends, including mailbox registers, heartbeat/state registers, semaphores, usage counters, halt/status registers, SRAM windows, and error registers.
- `struct bfa_mbox_cmd_s` and `struct bfa_ioc_mbox_mod_s` define the pending mailbox command queue and per-message-class callback table.
- `enum ioc_event`, `enum iocpf_event`, `struct bfa_ioc_s`, and `struct bfa_iocpf_s` describe the IOC and IOCPF state-machine surfaces.
- `struct bfa_ioc_hwif_s` is the ASIC hardware-interface vtable. Crossbow, Catapult, and Catapult2 implementations populate function pointers for PLL init, register mapping, port mapping, ISR mode, ownership reset, fail synchronization, firmware state access, and optional LPU read status.
- `struct bfa_ioc_notify_s` and `bfa_ioc_notify_init()` define the IOC event-notification callback mechanism used by dependent modules.
- The header also declares module state and APIs for ABLK, SFP, Flash, Diag, PHY, FRU, and DCONF operations; these modules share IOC mailbox, DMA, notification, and callback patterns.

## Control Flow
IOC users typically attach an IOC with `bfa_ioc_attach()`, initialize PCI context with `bfa_ioc_pci_init()`, claim DMA memory with `bfa_ioc_mem_claim()`, then drive lifecycle through `bfa_ioc_enable()`, `bfa_ioc_disable()`, `bfa_ioc_suspend()`, and `bfa_ioc_detach()`. ASIC-specific setup is indirect: callers select `bfa_ioc_set_cb_hwif()`, `bfa_ioc_set_ct_hwif()`, or `bfa_ioc_set_ct2_hwif()`, after which common code invokes callbacks through `ioc->ioc_hwif`.

Mailbox traffic flows through `bfa_ioc_mbox_queue()`, `bfa_ioc_mbox_send()`, `bfa_ioc_mbox_isr()`, and message-class registration via `bfa_ioc_mbox_regisr()` or `bfa_ioc_mbox_register()`. Firmware boot and validation paths use `bfa_ioc_boot()`, firmware-image chunk helpers, firmware version getters/comparators, and the state accessors in `struct bfa_ioc_hwif_s`.

Failure control flow is represented by IOC events (`IOC_E_HBFAIL`, `IOC_E_HWERROR`, `IOC_E_PFFAILED`, etc.), IOCPF events (`IOCPF_E_FAIL`, `IOCPF_E_TIMEOUT`, etc.), notification callbacks, heartbeat timers, and hardware-interface synchronization hooks. Modules listen through `notify_q` and react to `BFA_IOC_E_ENABLED`, `BFA_IOC_E_DISABLED`, or `BFA_IOC_E_FAILED`.

## Dependencies
The header includes `bfad_drv.h`, `bfa_cs.h`, and `bfi.h`, which provide driver/kernel glue, common BFA types, queue helpers, firmware interface constants, mailbox formats, and status values. It names many data types defined outside this file, including adapter attributes, flash/PHY/FRU/SFP/diag payloads, firmware image headers, and BFI register/message structures. The inline helpers depend on Linux list operations, endian conversion, MMIO accessors, and kernel integer types.

## Integration Points
- `bfa_ioc_cb.c` and `bfa_ioc_ct.c` implement the `bfa_ioc_hwif_s` backends declared here.
- `bfa_port.c` uses IOC status predicates, mailbox queueing, IOC notifications, DMA address helpers, and port-id lookup from this header.
- `bfa_modules.h` embeds `struct bfa_ioc_s` in `struct bfa_s` and aggregates modules whose declarations are partially housed in this header.
- Firmware-image externs (`bfi_image_cb`, `bfi_image_ct`, `bfi_image_ct2` and sizes) bind IOC boot/debug code to compiled firmware blobs.
- Notification and mailbox registration APIs make IOC the common dispatch hub for service modules such as port, CEE, flash, SFP, PHY, FRU, diag, and ABLK.

## Risks
- `struct bfa_ioc_hwif_s` is central and sparsely guarded; missing function pointers are only conditionally checked for some hooks, so backend initialization must be complete for the selected ASIC generation.
- DMA and SGE endian helpers are architecture-sensitive. Misuse can silently corrupt firmware-visible structures.
- Memory segment helpers append list entries only when sizes are nonzero; callers must initialize list heads and preserve cursor invariants outside this header.
- State-machine enums and trace enum comments require append-only changes to preserve external tooling compatibility.
- Many APIs are asynchronous and callback-driven; pending flags and callback pointers must be cleared consistently by implementations to avoid stale completion delivery.

## Test/Build Signals
This file is a header-only contract and should be validated by compiling all users that include it. Useful build signals include type-checking of all `struct bfa_ioc_hwif_s` assignments, mailbox message structure casts, DMA address helper use, and module aggregation in `struct bfa_s`. Runtime test signals should focus on IOC enable/disable, firmware mismatch handling, heartbeat failure notification, mailbox registration/dispatch, and dependent module cleanup on IOC disabled or failed events.
