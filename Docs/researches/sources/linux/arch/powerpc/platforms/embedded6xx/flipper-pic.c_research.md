# Research: sources/linux/arch/powerpc/platforms/embedded6xx/flipper-pic.c

## Purpose
Implements the Flipper interrupt controller used by the Nintendo GameCube. It provides mask/ack operations, an IRQ domain, cascade dispatch, reset-button state probing, and platform reset support.

## Important APIs/Data Structures
Defines the `flipper_pic` `irq_chip`, `flipper_irq_host`, `flipper_pic_probe()`, `flipper_quiesce()`, `flipper_platform_reset()`, and `flipper_is_reset_button_pressed()`. Register-level constants cover the controller mask, status, and reset registers.

## Control Flow
Probe locates the compatible OF node, maps the controller, quiesces it, creates a linear IRQ domain, and installs the cascade handler. At runtime, the cascade handler reads pending bits, maps hardware IRQs through the domain, and hands them to generic IRQ handling while board helpers can reset or inspect the reset-button latch.

## Dependencies
Depends on OF resource discovery, irqdomain APIs, generic IRQ chip helpers, and fixed Flipper register semantics. It is built only when GameCube-common support is enabled.

## Integration Points
Used directly by `gamecube.c`, which sets `.init_IRQ = flipper_pic_probe` and `.get_irq = flipper_pic_get_irq`, and by shutdown/restart paths that call `flipper_quiesce()` or `flipper_platform_reset()`. It is also indirectly relevant to USB Gecko early debug because that environment shares the same console-oriented platform family.

## Risks
Incorrect mask or ack semantics can wedge interrupt delivery globally because this controller sits at the root of the GameCube IRQ tree. The implementation also assumes only 32 interrupt lines and a specific physical mapping described by firmware.

## Test/Build Signals
Build signal is successful irqdomain linkage and no missing prototypes with the paired header. Runtime signal is that GameCube boots with functioning IRQ dispatch, reset-button reads, and restart behavior through Flipper reset.
