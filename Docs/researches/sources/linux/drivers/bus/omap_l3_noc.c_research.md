# Research: sources/linux/drivers/bus/omap_l3_noc.c

## Purpose

This file implements the OMAP4/OMAP5/DRA7/AM4372 L3 NoC error handler. It maps SoC-specific L3 modules, receives application/debug interrupt notifications, decodes which target logged the fault, prints a warning describing the transaction, and masks uncleareable sources so the system does not livelock on repeated faults.

## Important APIs/Data Structures

- `struct omap_l3` from the companion header carries the per-SoC module bases, flagmux descriptions, master tables, IRQ numbers, and master-address decode mask.
- `l3_interrupt_handler()` is the single IRQ handler shared by application and debug interrupts.
- `l3_handle_target()` performs the detailed target-side error decode, including standard-vs-custom error parsing, address extraction, master lookup, operation code lookup, and clearing of target error logs.
- `l3_noc_match[]` binds compatibles to static `struct omap_l3` templates defined in `omap_l3_noc.h`.
- `l3_resume_noirq()` restores masked flagmux bits after suspend/resume.

## Control Flow

- Probe matches a compatible string, copies the static SoC descriptor into a devm-allocated `struct omap_l3`, stores the runtime `dev` pointer, and maps the required L3 module resources.
- It then requests two non-threaded IRQs: one for debug errors and one for application errors.
- On interrupt, `l3_interrupt_handler()` determines which interrupt type fired, scans each configured module’s flagmux status register, filters out already-masked bits, finds the first set error source with `__ffs()`, and dispatches to `l3_handle_target()`.
- `l3_handle_target()` locates the target entry for the flag index, determines whether the target logged a standard or custom error, reads target-specific metadata registers, resolves the master ID to a human-readable name, emits a `WARN()` with decoded details, and clears the target’s stderr log.
- If a source cannot be decoded or cleared, the IRQ handler masks that source in hardware and remembers the masked bits in `flag_mux->mask_*_bits`. `l3_resume_noirq()` re-applies those masks after resume.

## Dependencies

- IRQ, MMIO, and platform-driver infrastructure from the generic kernel subsystems.
- SoC layout data, target tables, and master tables from `omap_l3_noc.h`.
- OF matching through `of_match_device()` and compatible-specific static data pointers.

## Integration Points

- Hardware fault reporting from the OMAP L3 interconnect reaches the kernel through the two IRQ lines this driver claims.
- The companion header supplies the static target/master metadata required to translate raw register fields into readable diagnostics.
- Platform suspend/resume uses the `dev_pm_ops` noirq resume hook to keep masked noisy sources suppressed across power transitions.

## Risks

- This is primarily a diagnostics-and-containment driver: it does not recover transactions, so any interconnect error is already a system-level fault by the time the handler runs.
- Only the first set source bit per interrupt path is handled, so simultaneous multi-source conditions may rely on refiring or persistent status bits.
- The masking logic intentionally sacrifices visibility for liveness on undocumented or uncleareable sources; once masked, further occurrences are suppressed.
- Use of `WARN(true, ...)` means each decoded error generates a stack trace, which is useful for triage but noisy in unstable systems.

## Test/Build Signals

- Build signal: the driver is registered by `postcore_initcall_sync(omap_l3_init)` and links against the static descriptors in the header.
- Runtime signal: a successful probe maps all required resources and requests both IRQs without error.
- Fault signal: decoded L3 errors appear as `WARN()` output containing master name, target name, opcode description, and access mode details.
- Suspend/resume signal: previously masked sources should remain masked after `l3_resume_noirq()`.
