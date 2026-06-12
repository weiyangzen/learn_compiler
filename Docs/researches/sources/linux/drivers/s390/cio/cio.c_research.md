# Research: sources/linux/drivers/s390/cio/cio.c

## Purpose
Implements the low-level s390 common I/O instruction wrappers and interrupt handling for subchannels. It starts, resumes, halts, clears, cancels, configures, enables, and disables subchannels, handles I/O interrupts, and provides console and transport-mode helpers.

## Important APIs/Data Structures
Global debug handles and the per-CPU `cio_irb` are defined here. Exported APIs include `cio_start_key()`, `cio_start()`, `cio_resume()`, `cio_halt()`, `cio_clear()`, `cio_cancel()`, `cio_cancel_halt_clear()`, `cio_commit_config()`, `cio_update_schib()`, `cio_enable_subchannel()`, `cio_disable_subchannel()`, `cio_tm_start_key()`, and `cio_tm_intrg()`. The file operates on `struct subchannel`, `struct schib`, and ORBs in `io_subchannel_private`.

## Control Flow
`cio_debug_init()` registers debug logs early. Start/resume/halt/clear/cancel issue the corresponding s390 I/O instruction and translate condition codes to Linux errors. `cio_commit_config()` loops over `msch()` with status-pending and busy handling until the desired SCHIB config sticks. `do_cio_interrupt()` uses TPI data, runs `tsch()`, updates the subchannel SCSW, and dispatches to the bound CSS driver's IRQ callback.

## Dependencies
Depends on s390 I/O assembly helpers, CSS/subchannel data structures, IRQ registration, tracepoints, CIO debug, channel-path helpers, blacklist state, and optional CCW console support.

## Integration Points
CSS and CHSC subchannel drivers call enable/disable/update helpers. `device.c` uses start/termination/configuration paths for ccw devices. The common interrupt handler dispatches into the `css_driver.irq` callback for I/O and CHSC subchannels.

## Risks
Condition-code translation is central to recovery behavior; incorrect `-EBUSY`, `-ENODEV`, or `-EACCES` mapping can wedge device state machines. Interrupt handling trusts `intparm` to reference a valid subchannel. `cio_commit_config()` must handle program checks and concurrent sense fallback without corrupting the cached SCHIB.

## Test/Build Signals
Build requires s390 CIO instruction support and IRQ plumbing. Runtime signals include successful IO_INTERRUPT registration, subchannel enable/disable, CCW and transport-mode start behavior, interrupt dispatch to CSS drivers, and console probing when `CONFIG_CCW_CONSOLE` is enabled.
