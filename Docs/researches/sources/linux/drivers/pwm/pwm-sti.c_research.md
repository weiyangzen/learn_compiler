# Research: sources/linux/drivers/pwm/pwm-sti.c

## Purpose
This driver supports STMicroelectronics STi PWM hardware that can provide both PWM outputs and capture inputs. PWM period is shared through prescaler fields, and capture uses interrupt-driven edge snapshots.

## Important APIs and Data Structures
`struct sti_pwm_chip` contains clocks, regmap, regmap fields, channel counts, PWM/capture limits, capture data, current configured PWM, configured bitmap, and enable count. `struct sti_cpt_ddata` stores three captured timestamps, an index, mutex, and waitqueue. `sti_pwm_ops` implements `.apply`, `.capture`, and `.free`.

## Control Flow
Probe reads `st,pwm-num-chan` and `st,capture-num-chan`, maps MMIO through regmap, requests an IRQ, allocates regmap fields, gets clocks, initializes capture waitqueues, and registers the chip. Apply validates PWM channel and polarity, configures shared prescaler only when compatible with existing configured channels, writes duty, and manages common output enable count. Capture arms edge detection, enables capture and interrupts, waits for two edges, computes period/duty from snapshots, and disables capture.

## Dependencies
The driver depends on OF properties, MMIO regmap, regmap fields, IRQ handling, waitqueues, mutexes, clocks, and the PWM core.

## Integration Points
The OF compatible is `st,sti-pwm`. Device tree channel-count properties decide whether PWM, capture, or both are available. Capture interrupts are acknowledged through `PWM_INT_ACK`.

## Risks
All PWM outputs share prescaler/period constraints; incompatible period requests return `-EINVAL`. Capture can time out and report zero period/duty for constant or absent input. In `sti_pwm_enable()`, an error enabling `cpt_clk` after `pwm_clk` is enabled does not unwind `pwm_clk`, and a regmap enable failure does not disable either clock.

## Test and Build Signals
Validation should include PWM-only, capture-only, and mixed configurations; shared-period conflicts; interrupt capture edge sequencing; and clock error path review. Build requires regmap, IRQ, waitqueue, clock, OF, and PWM support.
