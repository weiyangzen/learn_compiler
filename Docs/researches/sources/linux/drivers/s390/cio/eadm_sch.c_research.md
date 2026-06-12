# Research: sources/linux/drivers/s390/cio/eadm_sch.c

## Purpose
`eadm_sch.c` implements the s390 EADM subchannel driver used to start asynchronous operation blocks for storage class memory. It manages idle/busy ADM subchannels, EADM ORBs, timeouts, interrupts, CSS registration, and handoff to SCM completion handlers.

## Important APIs and Data Structures
- Exports `eadm_start_aob(struct aob *aob)`.
- Uses `struct eadm_private` from `eadm_sch.h` with an EADM ORB, timer, state, subchannel pointer, list node, and optional completion.
- Maintains global `eadm_list` protected by `list_lock` and per-subchannel `sch->lock`.
- Registers a `css_driver` for `SUBCHANNEL_TYPE_ADM`.

## Control Flow
- Probe allocates private state, enables the subchannel, assigns `EADM_SCH_ISC`, and adds the idle subchannel to the global list.
- `eadm_start_aob()` selects an idle subchannel, marks it busy, arms a timeout, builds an EADM ORB pointing to the AOB, and issues `ssch()`.
- Interrupt handling decodes EADM SCSW/ESW state, maps failures to block status, clears the timeout, calls `scm_irq_handler()`, marks the subchannel idle, and completes quiesce waiters.
- Timeout handling issues `csch()` and treats clear completion as timeout status.
- Remove/shutdown quiesce busy subchannels, disable them, remove list entries, and free private state.

## Dependencies
- Depends on CSS driver registration, low-level `ssch()`/`csch()`, `cio_enable_subchannel()`, `cio_disable_subchannel()`, `cio_update_schib()`, ISC registration, SCM AOB handling, and s390 debug features.
- Requires `css_general_characteristics.eadm` before module initialization continues.

## Integration Points
- `scm.c` receives completed AOBs through `scm_irq_handler()`.
- Storage drivers submit work via the exported `eadm_start_aob()`.
- CSS event handling can mark a previously not-operational EADM subchannel idle again after SCHIB refresh.

## Risks
- Busy/idle list state is shared between global and subchannel locks; ordering must remain consistent to avoid double assignment or missed idle subchannels.
- Timeout clear and normal interrupt both converge on completion; state checks prevent unsolicited completion but are race-sensitive.
- The probe path in this snapshot contains a duplicated `cio_enable_subchannel()` line, a likely build/behavior review signal.

## Test/Build Signals
- Build signals include module init/exit, `MODULE_DEVICE_TABLE(css, ...)`, and exported `eadm_start_aob`.
- Runtime signals include `eadm_log` debug entries, ADM IRQ accounting, AOB completions, timeout-to-clear behavior, and CSS subchannel event recovery.
- Test cases should cover no EADM facility, no idle subchannel, successful AOB, `ssch()` busy/not-operational returns, timeout clear, remove while busy, and SCM handler error propagation.
