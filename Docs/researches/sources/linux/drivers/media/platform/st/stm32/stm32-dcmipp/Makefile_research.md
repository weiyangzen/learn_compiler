# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/Makefile

## Purpose
This Makefile defines the object composition for the STM32 DCMIPP module. It links the core platform driver, common helpers, input bridge, byte processor, and byte capture node into one `stm32-dcmipp` driver object.

## Important APIs and Data Structures
- `stm32-dcmipp-y` lists `dcmipp-core.o`, `dcmipp-common.o`, `dcmipp-input.o`, `dcmipp-byteproc.o`, and `dcmipp-bytecap.o`.
- `obj-$(CONFIG_VIDEO_STM32_DCMIPP) += stm32-dcmipp.o` includes the linked object when the Kconfig symbol is enabled.

## Control Flow
Kbuild compiles each listed C file and links them into `stm32-dcmipp.o`. The parent STM32 media Makefile descends into this directory when `CONFIG_VIDEO_STM32_DCMIPP` is enabled.

## Dependencies
This Makefile depends on the `VIDEO_STM32_DCMIPP` Kconfig symbol and the five listed implementation files. The object list reflects the internal calls declared in `dcmipp-common.h` and used by `dcmipp-core.c`.

## Integration Points
The build composition allows `dcmipp-core.c` to call entity init/release functions implemented by input, byteproc, and bytecap files, and allows entity files to share helper functions implemented in `dcmipp-common.c`.

## Risks
Missing any listed object breaks module linkage because the core expects all entity init/release functions and common helpers. Adding a new DCMIPP entity requires updating this list and the topology configuration in the core driver together.

## Test and Build Signals
A successful `CONFIG_VIDEO_STM32_DCMIPP=m` build should produce one `stm32-dcmipp` module object from all five components. Link failures would indicate stale object lists or mismatched helper declarations.
