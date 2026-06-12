# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-common.c

## Purpose
Implements the low-level register helpers shared by the CV18xx clock operation code: set/clear/check single bits and wait for PLL lock completion.

## Important APIs/Data Structures
- `cv1800_clk_setbit()`, `cv1800_clk_clearbit()`, and `cv1800_clk_checkbit()`.
- `cv1800_clk_wait_for_lock()` with `PLL_LOCK_TIMEOUT_US`.
- Operates on `struct cv1800_clk_common`, which carries the MMIO base and shared spinlock.

## Control Flow
Set/clear helpers take the common spinlock, read-modify-write a single register bit, then release the lock. `cv1800_clk_checkbit()` performs an unlocked read for status queries. `cv1800_clk_wait_for_lock()` polls a status register until the specified lock bit is asserted or the timeout expires, warning on failure.

## Dependencies
- `<linux/io.h>` for MMIO.
- `<linux/iopoll.h>` for polling helper macros.
- `<linux/spinlock.h>` and `<linux/bug.h>`.
- Shared structure declarations from `clk-cv18xx-common.h`.

## Integration Points
- Called by CV18xx gate, divider, mux, audio, and PLL operation callbacks.
- Provides the locking and polling substrate that the higher-level clock ops rely on for safe hardware updates.

## Risks
- `cv1800_clk_checkbit()` is intentionally unlocked; if callers assume stronger consistency than the hardware provides, transient state may leak into rate/enable queries.
- Lock polling only warns on timeout, so callers may continue after a failed hardware lock.

## Test/Build Signals
- Build signal: helper object linked into the aggregated CV1800 driver.
- Runtime signal: `WARN_ON()` fires if PLL lock polling times out.
- No standalone tests are present; indirect validation comes from correct behavior of the higher-level clock ops.
