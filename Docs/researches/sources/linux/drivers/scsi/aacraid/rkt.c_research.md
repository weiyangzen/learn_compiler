# Research: sources/linux/drivers/scsi/aacraid/rkt.c

## Purpose

`rkt.c` is the hardware shim for Rocket/Drawbridge-derived adapters that mostly reuse the RX miniport but need a custom communication-selection hook and BAR mapping routine. Its main behavior is limiting message-mode queue depth for Rocket firmware.

## Important APIs and Data Structures

- `aac_rkt_init(struct aac_dev *dev)` installs RKT adapter operations and calls `_aac_rx_init`.
- `aac_rkt_select_comm(struct aac_dev *dev, int comm)` delegates to `aac_rx_select_comm` and caps queue depth for `AAC_COMM_MESSAGE`.
- `aac_rkt_ioremap(struct aac_dev *dev, u32 size)` maps/unmaps the RKT RX-compatible register window.
- Key data include `AAC_NUM_IO_FIB_RKT`, `dev->scsi_host_ptr->can_queue`, `dev->init->r7.max_io_commands`, `dev->regs.rkt`, `dev->base`, and `dev->IndexRegs`.

## Control Flow

Probe through `linit.c` calls `aac_rkt_init`, which sets `adapter_ioremap` and `adapter_comm`, then enters `_aac_rx_init`. The RX initializer maps registers via `aac_rkt_ioremap`, performs common RX startup, negotiates communication, and requests interrupts. If communication selection chooses `AAC_COMM_MESSAGE`, `aac_rkt_select_comm` first lets RX install message interrupt/delivery operations, then ensures the OS queue depth and firmware init field do not exceed the Rocket limit of 246 total FIBs including management FIBs.

## Dependencies

The file depends on `rx.c` for `_aac_rx_init` and `aac_rx_select_comm`, on shared register definitions in `aacraid.h`, and on Linux `ioremap`/`iounmap` and SCSI host declarations. It depends on the init structure layout used by `dev->init->r7.max_io_commands`.

## Integration Points

- `linit.c` maps multiple Rocket-class PCI identities to `aac_rkt_init`.
- `_aac_rx_init` supplies all common health, reset, interrupt, delivery, and adapter-start behavior.
- The queue-depth cap integrates with `commsup.c` FIB allocation because `aac_fib_setup` and later SCSI queueing use `scsi_host_ptr->can_queue`.

## Risks

- The queue-depth cap runs after FIB setup according to the local comment, so it is a mitigation for command issuing rather than a full reallocation of the FIB pool.
- If firmware or forced FIB-size settings advertise too many commands, failing to cap both `can_queue` and `max_io_commands` can overload Rocket adapters.
- `aac_rkt_ioremap` does not null pointers on unmap, unlike some other wrappers, so callers must not reuse stale `dev->base`/`dev->regs.rkt` after teardown.

## Test and Build Signals

Build signals include valid RKT register type definitions and successful linkage to RX helpers. Runtime signals include successful probe of Rocket-family IDs, `can_queue` capped to `AAC_NUM_IO_FIB_RKT` when message mode is selected, valid `IndexRegs` setup, successful RX interrupt handling, and clean remove/reset paths that call the ioremap callback with size zero.
