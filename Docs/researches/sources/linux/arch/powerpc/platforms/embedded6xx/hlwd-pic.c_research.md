# Research: sources/linux/arch/powerpc/platforms/embedded6xx/hlwd-pic.c

## Purpose
Implements the Hollywood interrupt controller used by the Nintendo Wii. It manages Broadway-side interrupt masking, Starlet/Broadway status handling, IRQ domain mapping, and cascaded dispatch.

## Important APIs/Data Structures
Defines the `hlwd_pic` `irq_chip`, `hlwd_irq_host`, `hlwd_pic_probe()`, `hlwd_quiesce()`, `hlwd_pic_irq_cascade()`, and an internal `__hlwd_pic_get_irq()` helper. Register definitions split status and mask registers for both Broadway and Starlet interrupt views.

## Control Flow
Initialization maps the controller, quiesces both interrupt views, creates a linear IRQ domain, and connects a cascade interrupt handler. At runtime, the cascade handler acknowledges the parent IRQ, pulls the next active Hollywood line from the controller, dispatches it generically, and restores the parent chip state.

## Dependencies
Depends on OF resources, irqdomain support, generic IRQ core APIs, and Wii-specific Hollywood register semantics. It is built only for Wii configurations.

## Integration Points
Used by `wii.c` during `.init_IRQ`, and its quiesce helper participates in shutdown sequencing. Because Wii includes both board-specific GPIO/reset logic and this interrupt root, the file is part of the minimal boot-critical stack for the platform.

## Risks
Broadway and Starlet interrupt state share the same controller block, so bad quiesce or ack behavior can interfere with system management interactions as well as normal IRQ delivery. The controller is also hardcoded to 32 lines and a single cascade path.

## Test/Build Signals
Build signal is successful compilation with irqdomain and OF support. Runtime signal is stable Wii interrupt delivery, proper cascade handling, and clean shutdown quiesce without interrupt storms or stuck lines.
