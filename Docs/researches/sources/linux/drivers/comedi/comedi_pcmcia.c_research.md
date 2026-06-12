# Research: sources/linux/drivers/comedi/comedi_pcmcia.c

## Purpose
This file is the Comedi PCMCIA bus glue layer. It exposes helper functions that let low-level Comedi drivers recover the owning `pcmcia_device`, enable/disable PCMCIA resources, and register or unregister a paired Comedi driver plus PCMCIA bus driver.

## Important APIs/Data Structures
- `comedi_to_pcmcia_dev(struct comedi_device *dev)`: casts `dev->hw_dev` back to the embedded `pcmcia_device`.
- `comedi_pcmcia_enable()`: runs `pcmcia_loop_config()` with either a caller callback or the local `comedi_pcmcia_conf_check()`, then calls `pcmcia_enable_device()`.
- `comedi_pcmcia_disable()`: delegates teardown to `pcmcia_disable_device()`.
- `comedi_pcmcia_auto_config()` / `comedi_pcmcia_auto_unconfig()`: wrappers around Comedi core `comedi_auto_config()` and `comedi_auto_unconfig()`.
- `comedi_pcmcia_driver_register()` / `comedi_pcmcia_driver_unregister()`: dual-registration helpers for Comedi and PCMCIA layers.
- `struct pcmcia_device`, `struct comedi_device`, `struct comedi_driver`, `struct pcmcia_driver`: the key integration objects.

## Control Flow
Probe paths in low-level PCMCIA Comedi drivers typically call `comedi_pcmcia_auto_config()`, which passes the embedded `struct device` into the generic Comedi auto-attach path. During low-level `auto_attach`, the driver can recover the PCMCIA object with `comedi_to_pcmcia_dev()` and then call `comedi_pcmcia_enable()` after setting `link->config_flags`. `comedi_pcmcia_enable()` optionally uses `comedi_pcmcia_conf_check()` to validate a nonzero config index and request I/O windows, then enables the device. Remove paths call `comedi_pcmcia_auto_unconfig()`, which hands teardown back to the Comedi core and eventually to the low-level `detach` handler, while low-level detach code may also call `comedi_pcmcia_disable()` to release PCMCIA state.

## Dependencies
- Linux PCMCIA core APIs: `pcmcia_loop_config()`, `pcmcia_request_io()`, `pcmcia_enable_device()`, `pcmcia_disable_device()`, `pcmcia_register_driver()`, `pcmcia_unregister_driver()`.
- Comedi core APIs from `drivers.c`: `comedi_auto_config()`, `comedi_auto_unconfig()`, `comedi_driver_register()`, `comedi_driver_unregister()`.
- Device-cast helper `to_pcmcia_dev()`.

## Integration Points
This file sits between bus-specific driver probe/remove callbacks and the generic Comedi attach lifecycle. It is designed for low-level drivers that use `module_comedi_pcmcia_driver()` rather than open-coding paired module init/exit paths. Its exported symbols are part of the public Comedi bus-helper interface.

## Risks
- `comedi_to_pcmcia_dev()` assumes `dev->hw_dev` points at a `pcmcia_device`-embedded `struct device`; misuse from another bus type would be invalid.
- `comedi_pcmcia_enable()` requires the low-level driver to set `config_flags` correctly before the call; this file does not validate that policy.
- Error unwinding is intentionally thin: if enable fails after partial configuration, the caller must follow the documented cleanup path.

## Test/Build Signals
- Pure helper module with exported GPL symbols and no driver table of its own.
- Compiles when Comedi PCMCIA support and Linux PCMCIA interfaces are available.
- Good integration signals are successful registration ordering and successful `comedi_auto_config()` invocation from a PCMCIA probe path.
