# Research: sources/linux/drivers/char/hw_random/mxc-rnga.c

## Purpose
Implements the older Freescale i.MX RNGA backend using the legacy `data_present`/`data_read` hwrng interface.

## Important APIs/data structures
- `struct mxc_rng { dev, rng, mem, clk }`.
- Callbacks `mxc_rnga_init()`, `mxc_rnga_cleanup()`, `mxc_rnga_data_present()`, `mxc_rnga_data_read()`.
- Probe/remove entry points `mxc_rnga_probe()` and `mxc_rnga_remove()`.

## Control flow
- Probe allocates state, enables the clock, maps MMIO, fills the hwrng callbacks, and registers the RNG.
- `init()` wakes the block from sleep, checks for oscillator death, and sets the GO bit.
- `data_present()` polls the FIFO-level field up to 20 times.
- `data_read()` reads one FIFO word, checks the error interrupt bit, clears it if necessary, and either returns 4 bytes or 0 on error.
- Cleanup clears the GO bit.

## Dependencies
- Clock framework, MMIO, OF matching, and the non-devm hwrng core API.

## Integration points
- Uses the classic `data_present`/`data_read` path rather than the newer `read()` callback.
- Explicit remove unregisters because registration is not device-managed.

## Risks
- No runtime PM; clock stays enabled for the lifetime of the driver instance.
- Error handling discards the just-read word when status indicates an error interrupt.
- Probe shown here does not store driver data before remove uses `platform_get_drvdata()`, so remove depends on external state that is never set in this file.

## Test/build signals
- Probe logs clock acquisition or registration failures.
- Validation is successful initialization without oscillator-dead errors and stable FIFO reads.
