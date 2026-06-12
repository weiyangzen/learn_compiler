# Research: sources/linux/drivers/i2c/busses/i2c-viai2c-common.c

## Purpose
`i2c-viai2c-common.c` provides shared byte-mode transfer, IRQ progression, bus-ready polling, and platform initialization for VIA/Wondermedia/Zhaoxin I2C controllers.

## Important APIs/Data Structures
The file operates on `struct viai2c` from the companion header. Exported APIs are `viai2c_wait_bus_not_busy()`, `viai2c_xfer()`, `viai2c_irq_xfer()`, and `viai2c_init()`. It tracks `msg`, `xfered_len`, `last`, `ret`, `tcr`, and platform-specific mode.

## Control Flow
`viai2c_xfer()` sets byte mode, optionally waits for WMT bus readiness, stores the current message, and dispatches read or write setup. Read/write setup configures CR/TCR/CDR and waits for the platform ISR to complete `i2c->complete`. `viai2c_irq_xfer()` advances one byte per interrupt, handles NACK on writes, sets RX/TX end bits, writes the next byte, and reports completion when message length is reached.

## Dependencies
The module depends on platform drivers that request IRQs, initialize clocks/timing, and call exported helpers. It uses MMIO register macros from `i2c-viai2c-common.h` and Linux completions.

## Integration Points
WMT and Zhaoxin drivers supply adapter algorithms and ISR wrappers while this core supplies the reusable message engine. `viai2c_init()` maps the first platform resource and stores driver data.

## Risks
The core has platform-specific branches for WMT and Zhaoxin, so new hardware variants can easily break sequencing. Zero-length writes use an internal `xfered_len = -1` sentinel in an unsigned-ish field context, which requires careful reasoning. Timeouts depend on platform ISR completion.

## Test/Build Signals
Build linkage should confirm GPL exports are consumed by the platform modules. Runtime signals include `timeout waiting for bus ready`, transfer `-ETIMEDOUT`, write NACK `-EIO`, and successful multi-message return counts.
