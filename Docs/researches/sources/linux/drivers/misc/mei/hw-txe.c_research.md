# Research: sources/linux/drivers/misc/mei/hw-txe.c

## Purpose
`hw-txe.c` implements the MEI hardware backend for TXE/SeC devices. It adapts the shared MEI core to TXE's dual-BAR IPC register model, aliveness/readiness handshakes, doorbell-based payload transfer, and flattened interrupt-cause tracking.

## Important APIs/Data Structures
The key operation table is `mei_txe_hw_ops`, providing readiness, firmware status, PG state, reset/start/config, interrupt control, buffer methods, write, read-header, and read callbacks. Exported initialization is `mei_txe_dev_init()`, which allocates `struct mei_device` plus `struct mei_txe_hw` and initializes the TXE aliveness wait queue. Internal TXE state includes `mem_addr[]`, `aliveness`, `readiness`, `slots`, `intr_cause`, and `wait_aliveness_resp`.

## Control Flow
Reset disables interrupts, settles any pending aliveness transition by polling, clears aliveness if requested, and clears host readiness. Start re-enables interrupts, waits for SEC readiness, clears stale interrupt status, requests aliveness, enables input-ready interrupts, marks output ready, and sets host ready. Writes copy the MEI header and payload into SEC input payload registers, then ring the input doorbell. Reads fetch the header and payload from bridge output payload registers and mark output ready. The IRQ path acknowledges high-level/bridge/SEC interrupt causes, updates readiness/aliveness, dispatches output-doorbell data to `mei_irq_read_handler()`, marks input-ready slots available, writes queued messages, completes callbacks, and re-enables interrupts.

## Dependencies
The file depends on `mei_dev.h`, `hw-txe.h`, `client.h`, `hbm.h`, and `mei-trace.h`. It uses PCI IRQ/MSI helpers, wait queues, runtime PM, and the shared read/write interrupt handlers.

## Integration Points
TXE probe code initializes BAR mappings in `struct mei_txe_hw` and installs `mei_txe_irq_quick_handler()`/`mei_txe_irq_thread_handler()`. `init.c` consumes the `mei_hw_ops` table through shared lifecycle functions. Sysfs firmware status reads call `mei_txe_fw_status()`.

## Risks
Aliveness and readiness are strict handshakes; timeout paths return `-ETIME` or `-EIO` and can prevent startup. Writes require aliveness and input-ready state, otherwise `-EAGAIN` is returned. The TXE host buffer is an emulation over a fixed 64-byte payload window, so message sizing differs from circular-buffer ME hardware. Interrupt cause flattening must not drop bits across MSI/non-MSI acknowledgement paths.

## Test/Build Signals
Build signals include successful TXE backend compilation and `mei_txe_dev_init()` linkage. Runtime signals include aliveness settling, readiness wakeup, successful HBM startup over TXE, input-ready/output-doorbell interrupts, and absence of reset loops or `Input is not ready` errors.
