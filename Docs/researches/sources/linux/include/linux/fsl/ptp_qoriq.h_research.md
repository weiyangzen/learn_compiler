# Research: sources/linux/include/linux/fsl/ptp_qoriq.h

## Purpose
`ptp_qoriq.h` defines QorIQ/eTSEC PTP hardware register layouts, bit masks, driver state, endian accessors, and PTP clock operation declarations.

## Important APIs/Data Structures
Register structs include `ctrl_regs`, `alarm_regs`, `fiper_regs`, `etts_regs`, and grouped `ptp_qoriq_registers`. Macros define register offsets, timer control/event/mask/status bits, default clock and FIPER periods, and external timestamp count. `struct ptp_qoriq` stores base address, register groups, lock, PTP clock/caps, resources, device, feature flags, IRQ, clock parameters, and endian-specific read/write callbacks. APIs include ISR, init/free, adjfine, adjtime, gettime, settime, enable, and external timestamp cleanup.

## Control Flow
The driver maps registers, initializes clock parameters and callbacks, handles IRQ events, and services PTP clock operations by reading/writing timer registers.

## Dependencies
It includes `linux/io.h`, `linux/interrupt.h`, and `linux/ptp_clock_kernel.h`.

## Integration Points
PTP hardware clock core, Ethernet timestamping drivers, interrupt handling, and platform resource management use this header.

## Risks
Endian callbacks must match hardware. Timer event masks, external timestamp FIFO support, and FIPER feature flags must be programmed consistently.

## Test/Build Signals
PTP driver build, PHC registration, time get/set, frequency and time adjustment, external timestamp events, IRQ handling, and big/little-endian platforms validate behavior.
