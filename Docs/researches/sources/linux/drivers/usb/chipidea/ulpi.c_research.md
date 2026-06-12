# Research: sources/linux/drivers/usb/chipidea/ulpi.c

## Purpose
This file provides ChipIdea ULPI viewport accessors and registers the controller with the Linux ULPI bus when platform data selects ULPI PHY mode.

## Important APIs/Data Structures
- `ci_ulpi_wait()` polls `OP_ULPI_VIEWPORT` until a requested busy/sync bit clears.
- `ci_ulpi_read()` wakes the ULPI viewport, starts a read transaction, waits for completion, and returns the register data byte.
- `ci_ulpi_write()` wakes the viewport, starts a write transaction with address and value, and waits for completion.
- `ci_ulpi_init()` configures PHY mode, installs `ci->ulpi_ops.read` and `.write`, and calls `ulpi_register_interface()`.
- `ci_ulpi_exit()` unregisters the ULPI interface and clears `ci->ulpi`.
- `ci_ulpi_resume()` waits for the ULPI sync-state bit after resume.
- Local register-field macros describe viewport bits: `ULPI_WAKEUP`, `ULPI_RUN`, `ULPI_WRITE`, `ULPI_SYNC_STATE`, `ULPI_ADDR()`, and `ULPI_DATA()`.

## Control Flow
Initialization exits immediately unless `ci->platdata->phy_mode` is `USBPHY_INTERFACE_MODE_ULPI`. In ULPI mode, `ci_ulpi_init()` first calls `hw_phymode_configure()` so viewport accesses work for PHY identification, then registers read/write callbacks with the ULPI subsystem.

Read and write operations both issue a wakeup transaction and wait for `ULPI_WAKEUP` to clear. Reads then issue `ULPI_RUN | ULPI_ADDR(addr)` and extract bits 15:8 from the viewport. Writes issue `ULPI_RUN | ULPI_WRITE | ULPI_ADDR(addr) | val` and wait for `ULPI_RUN` to clear.

Resume also exits for non-ULPI PHY modes. In ULPI mode it polls up to 100000 microseconds for `ULPI_SYNC_STATE` to appear.

## Dependencies
- ChipIdea core definitions and register helpers from `ci.h`.
- Platform PHY mode from `linux/usb/chipidea.h`.
- Linux ULPI interface registration from `linux/ulpi/interface.h`.
- Delay polling through `udelay()`.

## Integration Points
- Bridges ChipIdea's ULPI viewport register to the generic ULPI bus.
- Called by the ChipIdea core during controller initialization, cleanup, and resume.
- Uses `dev_get_drvdata(dev)` to recover the `struct ci_hdrc` for ULPI callback operations.

## Risks
- All operations use bounded polling; slow or wedged PHYs return `-ETIMEDOUT`.
- Viewport access assumes `hw_phymode_configure()` has selected ULPI-compatible PORTSC state.
- `ci_ulpi_init()` stores an error pointer in `ci->ulpi` if registration fails; callers must rely on the returned error and `ci_ulpi_exit()`'s `if (ci->ulpi)` behavior.
- Resume sync timing is hardware-sensitive and may expose platform-specific PHY wake delays.

## Test/Build Signals
- Build coverage needs ChipIdea configurations that include ULPI support paths.
- Runtime signals include successful ULPI interface registration, readable PHY ID registers through the ULPI bus, clean unregister on teardown, and successful resume without `-ETIMEDOUT`.
- Non-ULPI configurations should exercise the fast no-op paths in init and resume.
