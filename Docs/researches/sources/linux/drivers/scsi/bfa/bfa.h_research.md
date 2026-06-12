# Research: sources/linux/drivers/scsi/bfa/bfa.h

## Purpose

`bfa.h` is the central public and internal-facing header for the BFA Fibre Channel adapter layer. It binds the IOCFC core, interrupt dispatch, request/response circular queues, callback queues, chip-specific hardware methods, memory slices, and adapter-level wrapper APIs into one contract used by the Linux BR-series/QLogic BFA driver.

The file does not implement hardware behavior directly. Instead it defines the queue access macros, `struct bfa_iocfc_s`, IOCFC event model, exported IOCFC lifecycle functions, MSI-X entry points, chip-specific hardware hooks, and convenience wrappers around lower IOC services.

## Important APIs/Data Structures

- `bfa_isr_func_t` is the response queue message handler signature. `bfa_core.c` installs a table of these handlers by BFI message class.
- Request queue helpers include `bfa_reqq_pi`, `bfa_reqq_ci`, `bfa_reqq_full`, `bfa_reqq_next`, and `bfa_reqq_produce`. These operate over DMA-backed circular queues in `bfa->iocfc`.
- Response queue helpers include `bfa_rspq_pi`, `bfa_rspq_ci`, and `bfa_rspq_elem`, with `CQ_INCR` for power-of-two wrapping.
- `enum iocfc_event` names the IOCFC state-machine events, including init/start/stop/enable/disable requests, IOC enabled/disabled/failed notifications, dynamic config completion, and firmware config completion.
- `struct bfa_iocfc_s` is the main IOCFC state object. It stores the FSM function pointer, BFA backpointer, driver/firmware config, queue producer/consumer indexes, hardware queue IDs, host callback queue entries, DMA descriptors for config and queues, MMIO register addresses, chip-specific `bfa_hwif_s`, FAA query state, and segmented memory bookkeeping.
- `struct bfa_hwif_s` abstracts ASIC-specific register initialization, queue acknowledgement, MSI-X installation/uninstallation, interrupt mode, vector mapping, and RME vector range lookup.
- `struct bfa_iocfc_regs_s` carries BAR-mapped register pointers for interrupt status/mask plus CPE and RME queue registers.
- Public entry points include `bfa_iocfc_meminfo`, `bfa_iocfc_attach`, `bfa_iocfc_init`, `bfa_iocfc_start`, `bfa_iocfc_stop`, `bfa_iocfc_enable`, `bfa_iocfc_disable`, `bfa_iocfc_isr`, `bfa_iocfc_reset_queues`, `bfa_iocfc_get_attr`, `bfa_iocfc_israttr_set`, `bfa_attach`, `bfa_detach`, and completion queue helpers.

## Control Flow

The header describes a layered control flow:

1. A caller obtains defaults with `bfa_cfg_get_default`, computes memory with `bfa_cfg_get_meminfo`, allocates memory, then calls `bfa_attach`.
2. `bfa_attach` eventually calls `bfa_iocfc_attach`, which initializes IOCFC state, chip-specific `hwif` hooks, queue wait lists, callback queues, and the stopped FSM state.
3. `bfa_iocfc_init`, `bfa_iocfc_start`, `bfa_iocfc_enable`, `bfa_iocfc_disable`, and `bfa_iocfc_stop` send `enum iocfc_event` values into the state machine.
4. Queue users call `bfa_reqq_next` to reserve a BFI message slot, fill it, then call `bfa_reqq_produce` to tag it with the hardware queue ID, advance the producer index, and write the device producer index register.
5. If a request queue is full, modules enqueue `struct bfa_reqq_wait_s` entries through `bfa_reqq_wait`; the interrupt path later resumes them.
6. Hardware response queues are consumed by code in `bfa_core.c` using the `bfa_rspq_*` macros and the ISR dispatch table.
7. Deferred host callbacks are queued through `bfa_cb_queue`, `bfa_cb_queue_once`, or `bfa_cb_queue_status`, then processed by `bfa_comp_process`.

## Dependencies

`bfa.h` includes `bfad_drv.h`, `bfa_cs.h`, `bfa_plog.h`, `bfa_defs_svc.h`, `bfi.h`, and `bfa_ioc.h`. It relies on Linux kernel list primitives, MMIO access (`writel`), warning macros, endian types, DMA descriptor types, BFI message classes, and many BFA submodule types declared elsewhere.

The queue macros depend on `BFI_IOC_MAX_CQS`, `BFI_LMSG_SZ`, and firmware/driver queue element counts being power-of-two values. The chip-specific wrappers depend on `bfa_core.c` assigning valid `hwif` methods before interrupt enablement.

## Integration Points

This header is the contract between the Linux driver-facing `bfad` layer, the common IOC layer, and FC submodules such as FCP, FCXP, LPS, UF, RPORT, FCPORT, diagnostics, flash, PHY, FRU, CEE, and ABLK. It also bridges firmware mailbox messages from `bfi.h` into host data structures.

Hardware-specific code integrates through `bfa_hwcb_*`, `bfa_hwct_*`, and `bfa_hwct2_*` function declarations. Interrupt and MSI-X setup in `bfa_core.c` uses the wrapper macros defined here.

## Risks

- Queue wrap logic assumes queue element counts are powers of two. Non-power-of-two values would corrupt ring indexing.
- `bfa_reqq_ci` and `bfa_rspq_pi` dereference DMA shadow memory as `u32 *`; alignment and ownership must match firmware expectations.
- `bfa_reqq_produce` writes an MMIO producer index after mutating host state. Ordering assumptions are important around DMA visibility.
- Callback queue macros do not guard against double insertion except for `bfa_cb_queue_once`; callers must use the correct variant.
- Many macros evaluate parameters multiple times or expose internal layout; misuse can produce subtle side effects.
- `struct bfa_iocfc_s` combines lifecycle, DMA, queue, interrupt, FAA, and config state, so changes have broad integration impact.

## Test/Build Signals

Compile-time signals are strongest here: missing includes, changed structure fields, or mismatched prototypes should fail the BFA driver build. Runtime validation comes from IOCFC init/start/stop, interrupt enablement, request queue traffic, response queue completion handling, and callback processing. Specific smoke signals include successful firmware config reply handling, queue producer/consumer movement, no `WARN_ON` from queue bounds or unhandled ISR paths, and stable behavior across INTx and MSI-X modes.

