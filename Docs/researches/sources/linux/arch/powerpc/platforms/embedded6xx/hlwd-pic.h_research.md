# Research: sources/linux/arch/powerpc/platforms/embedded6xx/hlwd-pic.h

## Purpose
Declares the Hollywood PIC interface shared by the Wii board file and other local support code. It provides the minimum exported surface for IRQ setup and shutdown coordination.

## Important APIs/Data Structures
Declares `hlwd_pic_get_irq()`, `hlwd_pic_probe()`, and `hlwd_quiesce()`. No structs are defined; the header is purely about interface exposure.

## Control Flow
The header has no runtime path. It influences control flow indirectly by allowing `wii.c` to register the Hollywood interrupt controller as the machine’s IRQ source and to quiesce it during shutdown.

## Dependencies
Depends on the implementation in `hlwd-pic.c` and on consumers including the header in the correct board-specific build. The declarations assume standard kernel integer and init annotations are visible.

## Integration Points
Included by the Wii board code and any helper that needs explicit access to the Hollywood PIC lifecycle. It is the boundary between platform orchestration and the interrupt-controller implementation.

## Risks
Prototype drift is the main maintenance risk. The separate declaration of `hlwd_pic_get_irq()` is especially important because the IRQ getter is consumed by the machine descriptor rather than only internally.

## Test/Build Signals
Compile-time agreement between this header and `hlwd-pic.c` is the primary signal. Wii builds that wire `.get_irq` and `.init_IRQ` successfully provide practical confirmation.
