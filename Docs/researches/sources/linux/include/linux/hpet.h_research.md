# Research: sources/linux/include/linux/hpet.h

## Purpose
This header defines the in-kernel HPET register layout, register bit masks, platform data, and allocation interface.

## Important APIs/Data Structures
`struct hpet` models HPET memory-mapped registers, including capabilities, configuration, ISR, main counter, and variable timer array. `struct hpet_data` records physical/ioremapped address, IRQ count/state, and timer IRQs. Macros define capability, configuration, timer, and FSB interrupt-route masks. APIs include `hpet_reserve_timer` and `hpet_alloc`.

## Control Flow
Platform code describes an HPET via `hpet_data`, reserves timers by setting state bits, and allocates/registers the HPET. Timer code reads capabilities and configures comparator and interrupt-route fields.

## Dependencies
It includes `uapi/linux/hpet.h` and uses I/O memory and integer types.

## Integration Points
Architecture timer setup, HPET char-device support, and clockevent/clocksource code use these definitions to manage HPET hardware.

## Risks
The register structure maps hardware offsets, so padding and field sizes must remain exact. Timer indexes must be below `HPET_MAX_TIMERS`; state bit shifts assume valid timer IDs.

## Test/Build Signals
Build HPET-enabled architectures. Runtime signals include successful HPET allocation, comparator interrupts, legacy route configuration, FSB route handling, and correct timer reservation behavior.
