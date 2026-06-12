# Research: sources/linux/arch/powerpc/platforms/embedded6xx/gamecube.c

## Purpose
Registers the Nintendo GameCube machine description and board-level power/reset behavior. It is the top-level board file that ties the GameCube platform to the Flipper PIC and optional USB Gecko debug console.

## Important APIs/Data Structures
Defines `gamecube_probe()`, `gamecube_restart()`, `gamecube_power_off()`, `gamecube_shutdown()`, `gamecube_device_probe()`, and the final `define_machine(gamecube)`. It also declares a small OF match table for platform-bus population.

## Control Flow
Probe installs `pm_power_off`, initializes USB Gecko debug if enabled, and accepts the platform. The machine descriptor then routes IRQ setup to `flipper_pic_probe`, IRQ retrieval to `flipper_pic_get_irq`, restart to a Flipper reset followed by a spin loop, and shutdown to controller quiesce; a machine device initcall populates matching OF child devices.

## Dependencies
Depends on the Flipper PIC helpers, optional USB Gecko debug initialization, OF platform bus probing, and generic machine descriptor infrastructure. It also relies on local IRQ disable behavior before entering hardware reset/spin loops.

## Integration Points
This file is the entry point that makes the rest of the GameCube support reachable: `flipper-pic.c` provides interrupts and reset mechanics, while `usbgecko_udbg.c` can provide very early console support. It also exposes the platform to generic OF device instantiation.

## Risks
GameCube power-off is effectively a halt loop rather than a hardware power cut, so behavior depends on external platform expectations. The board file is also intentionally minimal, meaning missing support in helper modules immediately degrades core boot or shutdown behavior.

## Test/Build Signals
Build signal is successful registration of the `gamecube` machine and OF bus probe initcall. Runtime signal is that GameCube systems boot, dispatch interrupts through Flipper, restart correctly, and optionally emit early debug over USB Gecko.
