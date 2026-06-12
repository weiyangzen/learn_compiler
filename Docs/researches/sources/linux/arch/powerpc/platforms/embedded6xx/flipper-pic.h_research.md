# Research: sources/linux/arch/powerpc/platforms/embedded6xx/flipper-pic.h

## Purpose
Declares the Flipper PIC interface used by GameCube board code and other local helpers. It keeps the interrupt controller implementation details out of board files.

## Important APIs/Data Structures
Declares `flipper_pic_probe()`, `flipper_quiesce()`, `flipper_platform_reset()`, and `flipper_is_reset_button_pressed()`. The header does not define structs; its value is the small exported control surface.

## Control Flow
There is no runtime logic in the header. Compile-time inclusion allows machine descriptor code to wire GameCube boot, reset, and shutdown paths to the Flipper controller implementation.

## Dependencies
Depends on the corresponding `flipper-pic.c` implementation and on inclusion order that provides basic kernel types. The header is intentionally narrow and specific to the embedded6xx GameCube path.

## Integration Points
Included by `gamecube.c` and potentially other GameCube-related support code. It is the interface boundary between board orchestration and the interrupt-controller driver.

## Risks
The main risk is declaration drift or missing prototype exposure if the implementation surface changes. Because the header does not expose `flipper_pic_get_irq`, consumers must obtain that symbol from other declarations, making the interface slightly asymmetric.

## Test/Build Signals
Compilation of `gamecube.c` against this header is the immediate signal. Any prototype mismatch or missing declaration would surface during the embedded6xx GameCube build.
