# Research: sources/linux/drivers/comedi/drivers/quatech_daqp_cs.c

## Purpose
This file implements the Comedi PCMCIA driver for Quatech DAQP-208 and DAQP-308 data-capture cards. It supports analog input, analog output, and basic digital I/O, with asynchronous AI acquisition through the card FIFO and IRQ path.

## Important APIs/Data Structures
- `struct daqp_private` stores the programmed pacer divisor and a `stop` flag used to reject I/O during suspend.
- The register macro block defines the board’s FIFO, scanlist, trigger, pacer, and auxiliary control/status interface.
- `daqp_ai_insn_read()` performs synchronous single-shot analog input using the scanlist queue and FIFO.
- `daqp_ai_cmdtest()` and `daqp_ai_cmd()` implement asynchronous AI acquisition validation and programming.
- `daqp_interrupt()` drains FIFO samples into the Comedi buffer and raises async events.
- `daqp_auto_attach()` is the primary integration entry point from Comedi PCMCIA auto-configuration.

## Control Flow
- `daqp_auto_attach()` enables the PCMCIA function, captures the I/O base and IRQ, then allocates four subdevices: AI, AO, DI, and DO.
- Synchronous AI reads call `daqp_ai_set_one_scanlist_entry()`, reset the scan queue and FIFO, arm one conversion, wait on `daqp_ai_eos()`, and then fetch FIFO data via `daqp_ai_get_sample()`.
- Async AI setup in `daqp_ai_cmd()` programs the pacer, expands the chanlist into hardware scanlist entries, computes an interrupt threshold from FIFO size and stop count, arms FIFO interrupts, and starts conversion.
- IRQs enter `daqp_interrupt()`, which acknowledges event bits by reading `DAQP_STATUS_REG`, drains samples until FIFO empty or stop conditions fire, flags overflow or error cases, and calls `comedi_handle_events()`.
- Suspend/resume hooks only toggle `devpriv->stop`; all instruction handlers reject I/O with `-EIO` while the device is suspended.

## Dependencies
- Depends on `linux/comedi/comedi_pcmcia.h` for Comedi PCMCIA enable/disable and auto-config hooks.
- Uses Comedi async-buffer helpers, trigger validation helpers, and timeout infrastructure from the core API.
- Relies on PCMCIA resource management and IRQ allocation through `pcmcia_request_irq()` and `comedi_pcmcia_enable()`.

## Integration Points
- Registers via `module_comedi_pcmcia_driver(driver_daqp, daqp_cs_driver)`, combining a Comedi driver with a PCMCIA device driver.
- Maps the PCMCIA ID `0x0137:0x0027` to this driver.
- Exposes command-based AI only when an IRQ is available; otherwise the card still supports synchronous AI/AO/DIO instructions.
- Shares external connector lines between DI/DO and expansion/gain functions, which is documented in the subdevice comments and matters for user-space integration.

## Risks
- The file comment explicitly lists unsupported features such as external triggering, DA channel 1 timed modes, expansion board support, and most timer uses.
- Threshold computation intentionally trades precision for safety and may wait for extra samples beyond a requested finite stop count.
- Suspend handling is coarse-grained: it blocks I/O but does not rebuild any in-flight acquisition state on resume.
- Correct AI behavior depends on repeated status reads for event clearing; `daqp_clear_events()` documents cards that require multiple reads.

## Test/Build Signals
- The source comment marks the driver status as `works` and documents the supported/unsupported matrix.
- No dedicated test file in the listed set exercises this driver.
- Build integration is via both Comedi and PCMCIA module registration, so compilation checks both subsystems’ interfaces.
