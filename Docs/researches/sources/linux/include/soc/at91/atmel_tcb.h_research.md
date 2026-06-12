# Research: sources/linux/include/soc/at91/atmel_tcb.h

## Purpose
Defines the Atmel Timer/Counter Block (TCB) shared data structures and register bit fields. A TCB contains three configurable timer channels used for clock events, capture, waveform/PWM generation, quadrature decoding, and other timing functions.

## Important APIs/Data Structures
Important structures are `atmel_tcb_config`, describing counter width and optional generic clock/quadrature decoder support, and `atmel_tc`, describing a registered TCB block with platform device, mapped registers, id, IRQs, clocks, list node, and allocation state. `atmel_tc_divisors` exposes SoC-specific clock divisors. Macros cover block control/mode registers, channel register addressing, channel control/mode, capture and waveform mode fields, counter and compare registers, status bits, interrupt registers, and aggregate IRQ masks.

## Control Flow
TCB library/platform code registers available blocks. Client drivers allocate a block, enable the needed channel clocks, configure block-wide external clock routing, program each channel mode for capture or waveform operation, enable counters with `CLKEN` and `SWTRG`, and handle interrupts by reading status and masking/enabling events.

## Dependencies
Includes `<linux/compiler.h>` and `<linux/list.h>`, and relies on platform devices, clocks, MMIO annotations, booleans, and IRQ resources supplied by Linux headers in users. Consumers need clock and platform IRQ APIs.

## Integration Points
Used by AT91 timer, clocksource, PWM, and related drivers that share TCB hardware. The comments describe the resource model: clients request a block by number rather than binding directly to the platform device node, then obtain clocks/IRQs per channel.

## Risks
Channels may share physical clocks or IRQs, so drivers must enable all needed clocks and request shared IRQs when appropriate. The meaning of `ATMEL_TC_TIMER_CLOCKx` divisors is SoC-specific and should be read from `atmel_tc_divisors`. Capture and waveform bits overlap in CMR, so mode confusion can program wrong behavior.

## Test/Build Signals
Build signals include TCB library, timer, and PWM users compiling. Runtime signals include correct channel allocation, clock divisor selection, shared IRQ handling, synchronized counters through BCR, accurate capture events, and stable waveform/PWM output.
