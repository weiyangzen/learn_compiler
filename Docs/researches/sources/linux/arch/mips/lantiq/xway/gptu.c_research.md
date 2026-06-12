# Research: sources/linux/arch/mips/lantiq/xway/gptu.c

## Purpose
- Turns the XWAY GPTU timer block into a small clkdev-based timer resource provider, exposing six timer channels that consumers can enable or disable through clock handles.

## Important APIs/Data Structures
- `gptu_enable()` and `gptu_disable()` back per-timer `struct clk` objects registered by `clkdev_add_gptu()`.
- `gptu_probe()` owns resource discovery, block initialization, magic-ID verification, and timer clock registration.
- `irqres[6]` captures the six timer IRQ resources, and `timer_irq_handler()` acknowledges timer interrupts in `GPTU_IRNCR`.

## Control Flow
- Platform-driver registration happens at `arch_initcall` time.
- Probe resolves six IRQs from DT, maps the register block, enables the parent clock, powers up the GPTU, verifies the `GPTU_MAGIC` ID, and then registers six named timer clock handles (`timer1a` through `timer3b`).
- When a consumer enables one of those clocks, the code requests the corresponding IRQ, programs the timer into counter mode with interrupt enabled, seeds reload state, enables the bit in `GPTU_IRNEN`, and starts the run register.
- Disable reverses that programming and frees the IRQ.

## Dependencies
- Depends on the local clk wrapper layer, generic platform/OF IRQ support, and a DT node compatible with `lantiq,gptu-xway`.
- Requires a parent clock exposed through normal `clk_get(&pdev->dev, NULL)` lookup.

## Integration Points
- This is not a generic clock source driver; it is a platform-specific timer multiplexer whose users retrieve named `struct clk` handles from clkdev.
- It relies on the XWAY PMU/sysctrl setup having already created the parent clock for the GPTU device.

## Risks
- Mixing timer allocation with clk enable semantics is unconventional, so misuse by consumers could leak IRQs or leave timers armed longer than expected.
- A bad IRQ table or magic-ID mismatch prevents timer exposure entirely.

## Test/Build Signals
- Successful probe logs `gptu: 6 timers loaded`.
- Validation comes from consumers being able to acquire and toggle named timer clocks without IRQ registration failures.
