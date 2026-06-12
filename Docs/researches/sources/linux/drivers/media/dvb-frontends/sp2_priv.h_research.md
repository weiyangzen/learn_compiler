# Research: sources/linux/drivers/media/dvb-frontends/sp2_priv.h

## Purpose
`sp2_priv.h` defines private state and register bit constants for the CIMaX SP2/SP2HF CI driver. It is included by `sp2.c` and separates internal implementation details from the public `sp2.h` interface.

## Important APIs and Data Structures
- `struct sp2` is the driver-private object stored as I2C client data. It contains cached CAM status, the `i2c_client`, owning `dvb_adapter`, embedded `dvb_ca_en50221`, current module access type, throttling timestamp for status polling, board private data, and board CI callback pointer.
- `SP2_CI_ATTR_ACS` and `SP2_CI_IO_ACS` define access-selector values for attribute and I/O space.
- `SP2_CI_WR` and `SP2_CI_RD` encode write/read operations passed to the board callback.
- `SP2_MOD_CTL_*` constants define module-control register bits: CAM detect, auto mode, access selector bits, hardware-address detect, TS input/output enables, and reset.

## Control Flow
`sp2.c` allocates `struct sp2` in probe, fills it from platform data, and assigns it to `i2c_set_clientdata()`. `sp2_init()` initializes the embedded CA structure and resets `module_access_type`. CAM operations compare requested access selector values with `module_access_type`, update module-control register bits when needed, then invoke the callback stored in `ci_control`. Polling uses `status` and `next_status_checked_time` to avoid repeated I2C reads.

## Dependencies
The header includes `sp2.h` for the public config and EN50221 declarations, plus `<media/dvb_frontend.h>` for DVB media types used indirectly by the SP2 driver environment.

## Integration Points
This private state is the glue between the Linux I2C device model, DVB CA EN50221 core, and board-specific CAM bus callback. Register bit definitions are consumed directly by reset, TS enable, status poll, and access-space switching code in `sp2.c`.

## Risks
- `ci_control` remains a `void *` at the private-state level, preserving the public header's lack of function pointer type safety.
- `module_access_type` is cached separately from hardware state; external register changes could desynchronize the cache.
- Register constants only describe module A control register usage in this implementation. Although comments mention module B at `0x09`, the driver registers one slot and always uses slot `0`.

## Test and Build Signals
Build coverage should validate this header compiles through `sp2.c` and does not leak private symbols into unrelated translation units. Runtime signals include correct caching of `module_access_type`, one-second poll throttling via `next_status_checked_time`, and expected mapping of `SP2_MOD_CTL_DET`, `SP2_MOD_CTL_RST`, `SP2_MOD_CTL_TSIEN`, and `SP2_MOD_CTL_TSOEN` to CAM present/reset/TS behavior.
