# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/ptp.c

## Purpose

This file implements the Marvell OcteonTX2/CN10K PTP PCI function used by the RVU Admin Function driver. It maps the PTP hardware BAR, starts and calibrates the hardware clock, handles silicon errata for early CN10K revisions, exposes the PTP PCI driver object, and services RVU mailbox requests for clock read, timestamp read, frequency adjustment, time adjustment, PPS, threshold programming, and capability discovery.

## Important APIs/Data Structures

- `struct pci_driver ptp_driver` is exported for registration by `rvu.c` during module init.
- `struct ptp *ptp_get(void)` and `void ptp_put(struct ptp *ptp)` provide RVU with a reference to the probed PTP block.
- `void ptp_start(struct rvu *rvu, u64 sclk, u32 ext_clk_freq, u32 extts)` initializes the hardware clock rate, optional external clock/timestamp GPIO configuration, PTP enable bit, rollover registers, and compensation register.
- `rvu_mbox_handler_ptp_op()` dispatches PTP mailbox operations such as `PTP_OP_ADJFINE`, `PTP_OP_GET_CLOCK`, `PTP_OP_GET_TSTMP`, `PTP_OP_SET_THRESH`, `PTP_OP_PPS_ON`, `PTP_OP_ADJTIME`, and `PTP_OP_SET_CLOCK`.
- `rvu_mbox_handler_ptp_get_cap()` reports `PTP_CAP_HW_ATOMIC_UPDATE` when the RVU/PTP pairing supports atomic timestamp update.
- `enum atomic_opcode` maps hardware atomic clock commands for set, increment, and decrement.
- PTP CSRs such as `PTP_CLOCK_CFG`, `PTP_CLOCK_HI`, `PTP_CLOCK_COMP`, `PTP_TIMESTAMP`, `PTP_NANO_TIMESTAMP`, and rollover registers define the hardware programming model.

## Control Flow

- PCI probe allocates `struct ptp`, enables the device, maps BAR0, stores it in driver data, assigns `first_ptp_block`, initializes `ptp_lock`, and selects the timestamp read function. Early CN10K A0/A1 devices use seconds-plus-nanoseconds reads and an hrtimer workaround; other devices read nanoseconds directly.
- RVU probe calls `ptp_get()` before hardware resource setup. After firmware data is mapped, `rvu.c` calls `ptp_start()` with SCLK and optional external clock/timestamp settings.
- `ptp_start()` validates the source clock, computes `clock_rate`, programs rollover values when atomic update is supported, enables the clock in `PTP_CLOCK_CFG`, triggers an atomic set operation, and writes the initial compensation value.
- Mailbox PTP requests enter `rvu_mbox_handler_ptp_op()`, which validates that `rvu->ptp` is present and delegates to local helpers for frequency adjustment, clock/timestamp reads, PPS configuration, threshold updates, or atomic time set/adjust.
- PPS on early CN10K revisions uses `ptp_config_hrtimer()` and `ptp_reset_thresh()` to periodically reprogram the PPS threshold around the one-second rollover erratum.
- PCI remove cancels the errata hrtimer if active, clears the PTP enable bit, and frees the driver object.

## Dependencies

- Linux PCI, MMIO, hrtimer, ktime, spinlock, bitfield, and module APIs.
- RVU state and silicon helpers from `rvu.h`, including `is_rvu_otx2()`.
- Mailbox request/response definitions and PTP operation IDs from `mbox.h`.
- `ptp.h` for `struct ptp` and exported function declarations.

## Integration Points

- `rvu.c` registers `ptp_driver`, obtains `rvu->ptp` with `ptp_get()`, starts the PTP clock after firmware data setup, and releases it with `ptp_put()`.
- PF/VF netdev drivers reach this file through RVU mailbox messages handled by `rvu_mbox_handler_ptp_op()` and `rvu_mbox_handler_ptp_get_cap()`.
- `rvu_cgx.c` and RPM/CGX MAC operations configure packet timestamp prepend and parsing behavior separately; this file owns the central PTP clock/timestamp block.
- Firmware data supplies the PTP source clock frequency, external clock rate, and external timestamp selection used by `ptp_start()`.

## Risks

- The global `first_ptp_block` assumes a single effective PTP block and stores probe errors for deferred handling; incorrect lifetime handling would affect RVU probe ordering.
- Early CN10K errata paths have different read, compensation, PPS, and atomic capability behavior. Treating all CN10K devices uniformly would produce clock drift or broken PPS.
- Atomic adjust logic handles sub-second deltas differently from larger deltas. Negative large adjustments depend on current `PTP_CLOCK_HI` handling and should be reviewed carefully for boundary behavior.
- `ptp_get_tstmp()` decodes timestamp format differently for CN10K A devices; using the wrong format would corrupt event timestamps.
- The hrtimer PPS workaround writes hardware thresholds asynchronously and depends on canceling the timer during remove and PPS disable.

## Test/Build Signals

- Build signal: `ptp_driver` must compile and link with `rvu.c` module init, and mailbox handler prototypes must match `MBOX_MESSAGES`.
- Probe signal: successful `pcim_enable_device()`, BAR0 mapping, and non-error `ptp_get()` during RVU probe.
- Runtime signal: `PTP_OP_GET_CLOCK`, `PTP_OP_SET_CLOCK`, `PTP_OP_ADJTIME`, and `PTP_OP_ADJFINE` should return sane monotonic or adjusted clock values through the mailbox.
- PPS signal: enabling PPS should reject periods above 8 seconds and reject non-1-second periods on CN10K errata devices.
- Capability signal: `PTP_CAP_HW_ATOMIC_UPDATE` should be absent on OcteonTX2 and early CN10K A0/A1 variants, and present on supported newer silicon.
