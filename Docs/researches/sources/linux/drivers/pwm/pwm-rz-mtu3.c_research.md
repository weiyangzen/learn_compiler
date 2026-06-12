# Research: sources/linux/drivers/pwm/pwm-rz-mtu3.c

## Purpose
This driver exposes Renesas RZ/G2L MTU3a timer outputs as 12 logical PWM channels mapped over seven hardware timer channels. Each logical PWM corresponds to an IO pin, while period, prescaler, and counter resources are shared by the underlying MTU channel.

## Important APIs and Data Structures
`struct rz_mtu3_pwm_chip` holds the shared clock, mutex, clock rate, per-hardware-channel user and enable counts, cached prescalers, and channel mapping. `struct rz_mtu3_channel_io_map` maps logical PWM numbers to hardware channels and IO counts. The driver uses MFD-provided `struct rz_mtu3_channel` and helper functions such as `rz_mtu3_enable()`, `rz_mtu3_disable()`, and channel register accessors.

## Control Flow
Probe receives parent MTU3 data, skips unsupported MTU5 and MTU8, builds channel mappings, enables the shared clock, fixes its rate, enables runtime PM, and registers 12 PWMs. Request and free acquire/release underlying MTU channels only for the first and last logical user. Apply rejects inverted polarity, disables if requested, otherwise locks, computes period ticks and prescaler, handles shared-prescaler restrictions, writes TCR/TGR registers while stopping the counter if required, then enables the IO and channel.

## Dependencies
The driver depends on the RZ MTU3 MFD interface, common clocks, runtime PM, mutex locking, bitfield helpers, and the PWM core. The clock rate is constrained to at most 1 GHz to avoid arithmetic overflow.

## Integration Points
This is a child platform driver named `pwm-rz-mtu3` rather than an OF-matched standalone MMIO device. It integrates with parent MTU3 channel ownership APIs and with runtime PM callbacks that prepare and unprepare the shared clock.

## Risks
Multiple logical PWMs sharing one MTU hardware channel cannot freely change prescaler; incompatible requests return `-EBUSY`. Only normal polarity is accepted. Disable drives outputs to Hi-Z according to the source comment, so external circuitry determines inactive behavior.

## Test and Build Signals
Validation should exercise sibling IO requests, shared-channel period conflicts, runtime suspend/resume clock handling, and `.get_state()` for both first and second IO paths. Build requires the RZ MTU3 MFD definitions.
