# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_btrs.h

## Purpose
Declares the buttress-control interface used for workpoint management, D0i3 transitions, telemetry, interrupts, and low-level platform interrogation.

## Important APIs/Data Structures
- PLL-related constants: `PLL_PROFILING_FREQ_DEFAULT`, `PLL_PROFILING_FREQ_HIGH`.
- DCT tuning constants: `DCT_DEFAULT_ACTIVE_PERCENT` and `DCT_PERIOD_US`.
- Public APIs cover info initialization, frequency-ratio init, workpoint drive, D0i3 enable/disable, idle checks, IP reset, profiling-frequency programming, ATS diagnostics, clock relinquish control, frequency queries, IRQ handlers, DCT mailbox exchange, telemetry getters, global/local interrupt masks, failure diagnosis, and platform read.

## Control Flow
Higher-level hardware code uses this API surface to:
1. Initialize buttress-derived hardware metadata.
2. Drive PLL/workpoint changes during power transitions.
3. Enter or exit low-power D0i3.
4. Enable IRQs and diagnose buttress-origin failures.
5. Read telemetry and respond to DCT requests.

## Dependencies
- Includes `ivpu_drv.h`, both host register headers, and `ivpu_hw_reg_io.h`.
- Implemented in `ivpu_hw_btrs.c`.

## Integration Points
- `ivpu_hw.c` delegates most power-state and frequency management to this interface.
- `ivpu_hw.h` exposes many of these functions through inline wrappers.
- Debugfs DCT and profiling controls eventually feed into this layer.

## Risks
- The API spans both Meteor Lake-style and Lunar Lake-style buttress blocks, so version mismatches are high risk.
- Several functions interact directly with reset or IRQ masking; incorrect ordering can wedge the device.

## Test/Build Signals
- Build signal is straightforward linkage against `ivpu_hw_btrs.c`.
- Runtime signals include successful workpoint transitions, D0i3 entry/exit, interrupt handling, telemetry reads, and recovery triggering on buttress faults.
