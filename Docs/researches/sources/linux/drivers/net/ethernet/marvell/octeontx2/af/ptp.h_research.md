# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/ptp.h

## Purpose

This header defines the local PTP driver state and the small interface used by the RVU Admin Function driver to acquire, release, and start the PTP hardware block. It is the contract between `ptp.c` and RVU core code.

## Important APIs/Data Structures

- `struct ptp` stores the PCI device, MMIO register base, selected timestamp read callback, spinlock, optional hrtimer state, and current clock rate/period metadata.
- `struct ptp *ptp_get(void)` returns the probed PTP block or an error pointer when the block is absent, not probed, or failed.
- `void ptp_put(struct ptp *ptp)` releases the PCI reference acquired by `ptp_get()`.
- `void ptp_start(struct rvu *rvu, u64 sclk, u32 ext_clk_freq, u32 extts)` starts and configures the hardware clock once RVU has firmware clock data.
- `extern struct pci_driver ptp_driver` allows `rvu.c` to register and unregister the PTP PCI driver.

## Control Flow

- `ptp.c` populates `struct ptp` during PCI probe and stores register/timer/read-function state.
- `rvu.c` includes this header, registers `ptp_driver`, calls `ptp_get()` during RVU probe, later calls `ptp_start()` if firmware data is available, and calls `ptp_put()` during cleanup.
- The `read_ptp_tstmp` function pointer is selected by `ptp.c` based on silicon errata and is used internally by mailbox clock reads.

## Dependencies

- Linux timecounter/time64, spinlock, hrtimer-compatible time types, and PCI driver declarations.
- Forward declaration of `struct rvu` avoids requiring all RVU definitions in this small interface.

## Integration Points

- `rvu.h` includes this header so `struct rvu` can hold `struct ptp *ptp`.
- `rvu.c` uses the exported functions and `ptp_driver` declaration as part of combined CGX/PTP/MCS/RVU module registration.
- Mailbox handlers are implemented in `ptp.c`, but their prototypes are generated through the broader mailbox declaration machinery in `rvu.h`.

## Risks

- `clock_rate` and `clock_period` are `u32`; callers must pass values that fit after MHz-to-Hz conversion or external clock selection.
- `read_ptp_tstmp` must be initialized before any mailbox clock read. A partially initialized `struct ptp` would be unsafe.
- The hrtimer fields are meaningful only for the CN10K errata path, so cleanup code must know whether the timer was initialized and active.

## Test/Build Signals

- Build signal: including this header from both `ptp.c` and `rvu.h` must not create circular type definition failures.
- Probe signal: `rvu->ptp` should transition from an error or null state to a valid `struct ptp *` only after `ptp_driver` has successfully bound.
- Runtime signal: mailbox PTP reads should indirectly exercise the configured `read_ptp_tstmp` callback without null dereferences.
