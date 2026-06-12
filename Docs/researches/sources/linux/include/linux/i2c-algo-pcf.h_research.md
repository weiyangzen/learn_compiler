# Research: sources/linux/include/linux/i2c-algo-pcf.h

## Purpose
This header defines the algorithm interface for PCF8584-style I2C adapters. It abstracts low-level register operations while the generic PCF algorithm drives transfers.

## Important APIs/Data Structures
`struct i2c_algo_pcf_data` provides private data, `setpcf` and `getpcf` register/control callbacks, `getown` and `getclock` callbacks, `waitforpin`, optional `xfer_begin` and `xfer_end`, and `lab_mdelay` for lost-arbitration backoff in multi-master systems. `i2c_pcf_add_bus()` registers an adapter using this algorithm.

## Control Flow
The low-level driver supplies callbacks for control/status access. The algorithm begins a transfer, performs PCF-specific bus operations, waits for the controller pin/interrupt indication, handles arbitration loss using the configured backoff, then ends the transfer.

## Dependencies
It depends on `struct i2c_adapter` declarations from the I2C core, usually through including `linux/i2c.h` before or alongside this header.

## Integration Points
It integrates with legacy PCF8584-compatible controller drivers and the I2C core.

## Risks
Multi-master arbitration handling depends on a sensible `lab_mdelay`. Callback naming reflects old PCF terminology, so mis-mapping control indexes to hardware registers is easy. Missing wait or begin/end hooks can cause races with platform-specific IRQ or bus gating.

## Test/Build Signals
Build PCF adapter users. Runtime signals include transfer completion, arbitration-loss recovery, multi-master operation, and correct own-address/clock retrieval.
