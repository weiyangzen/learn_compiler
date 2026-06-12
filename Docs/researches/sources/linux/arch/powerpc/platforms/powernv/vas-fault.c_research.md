# Research: sources/linux/arch/powerpc/platforms/powernv/vas-fault.c

## Purpose
This file handles PowerNV VAS page-fault reporting for user send windows. It sets up one special receive "fault window" per VAS instance, drains its FIFO of fault CRBs, updates user completion status, and returns credits to both the fault window and the originating send window.

## Important APIs/Data Structures
- `VAS_FAULT_WIN_FIFO_SIZE` fixes the per-instance fault FIFO allocation at 4 MiB.
- `vas_fault_handler()` is the IRQ top half that coalesces work.
- `vas_fault_thread_fn()` is the threaded handler that drains valid CRBs.
- `vas_setup_fault_window()` allocates the FIFO and opens the dedicated receive window.
- `vinst->fault_lock`, `fifo_in_progress`, `fault_crbs`, `fault_fifo`, and `fault_win` are the key instance-side state fields used here.

## Control Flow
`vas_setup_fault_window()` allocates and invalidates the FIFO, populates a `vas_rx_win_attr` for `VAS_COP_TYPE_FAULT`, and opens the receive window. That window is later tied to an IRQ from `vas.c`.

When NX raises an interrupt, `vas_fault_handler()` takes `fault_lock` and decides whether a worker thread is already draining the FIFO. If so, it returns `IRQ_HANDLED`; otherwise it sets `fifo_in_progress` and returns `IRQ_WAKE_THREAD`.

The thread function loops until it reaches an invalid FIFO entry. Each iteration computes the next FIFO slot from `fault_crbs`, validates it using `pswid` and `CCW0_INVALID`, copies the CRB to a stack buffer, invalidates the on-FIFO copy, returns one credit to the fault window, and resolves the originating send window through `vas_pswid_to_window()`. For user windows it updates the CSB via `vas_update_csb()` and then returns one send-window credit.

## Dependencies
- VAS internal state and helpers from `vas.h`.
- NX CRB format and copy/paste fault semantics from the PowerPC accelerator stack.
- Threaded IRQ support and MMU context headers used by the user-window status update path.

## Integration Points
- `vas.c` requests the threaded IRQ and calls `vas_setup_fault_window()` during instance initialization.
- `vas-window.c` supplies `vas_return_credit()` and `vas_pswid_to_window()`.
- User-space VAS send windows rely on this file for page-fault recovery and forward progress.

## Risks
- The FIFO protocol is delicate: valid-entry detection depends on both `pswid` and the reserved CCW bit.
- A bad or stale PSWID can leave the kernel unable to identify the original window, at which point the code only logs and warns.
- The fixed FIFO size is a throughput tradeoff; heavy fault bursts can still backpressure the hardware through credits.

## Test/Build Signals
- Active only when a VAS instance successfully allocates an IRQ and fault window.
- Observable runtime signals include fault-window creation logs and threaded IRQ registration.
- The code is structured around IRQ top-half/threaded-half division, which is a strong build-time clue that `request_threaded_irq()` is expected to succeed on this platform.
