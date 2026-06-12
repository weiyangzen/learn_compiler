# Research: sources/linux/drivers/char/hw_random/imx-rngc.c

## Purpose
Implements the Freescale i.MX RNGB/RNGC backend with interrupt-driven self-test/seeding, runtime PM, and autosuspend.

## Important APIs/data structures
- `struct imx_rngc { dev, clk, base, rng, rng_op_done, err_reg }`.
- IRQ helpers `imx_rngc_irq_mask_clear()` and `imx_rngc_irq_unmask()`.
- Validation paths `imx_rngc_self_test()` and `imx_rngc_init()`.
- Read/IRQ hooks `imx_rngc_read()`, `imx_rngc_irq()`.
- Module parameter `self_test`.

## Control flow
- Probe maps registers, enables the clock long enough to read version/type, requests an IRQ, optionally runs a self-test, enables runtime PM/autosuspend, and registers the hwrng.
- `init()` runtime-resumes the device, clears errors, unmask interrupts, repeatedly issues seed commands until statistical errors stop recurring, then enables auto-seed.
- IRQ handler snapshots status/error, clears/masks interrupts, and completes waiters when self-test or seed generation finishes.
- `read()` runtime-resumes the block, drains FIFO words while no error bit is set, then autosuspends.
- Cleanup reenters runtime PM and masks/clears interrupts.

## Dependencies
- Clock framework, runtime PM, interrupt handling, OF matching, and `devm_hwrng_register()`.
- Hardware type filtering via the version register to distinguish RNGB/RNGC from unsupported RNGA.

## Integration points
- Uses quality 19, intentionally much lower than true-entropy drivers.
- System/runtime sleep hooks disable and reenable the clock around PM transitions.

## Risks
- Initialization depends on IRQ-driven completion for both self-test and seeding.
- Statistical seeding errors are retried in a loop, so broken hardware can hang initialization until timeout.
- Read path ignores the `wait` parameter and returns `-EIO` if no word was drained.

## Test/build signals
- Runtime logs identify unsupported RNG types, self-test failure, IRQ setup failure, and registration failure.
- Successful probe prints whether RNGB or RNGC was registered and the hardware revision.
