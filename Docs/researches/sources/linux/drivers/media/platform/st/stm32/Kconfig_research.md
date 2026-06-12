# Research: sources/linux/drivers/media/platform/st/stm32/Kconfig

## Purpose
This Kconfig fragment declares STM32 media platform driver options for CSI, DCMI, DCMIPP, and DMA2D. It controls which drivers can be selected, what framework dependencies are required, and which helper subsystems are selected automatically.

## Important APIs and Data Structures
- `VIDEO_STM32_CSI` enables the STM32 Camera Serial Interface V4L2 subdevice driver.
- `VIDEO_STM32_DCMI` enables the STM32 Digital Camera Memory Interface capture driver.
- `VIDEO_STM32_DCMIPP` enables the DCMIPP media-controller pipeline driver.
- `VIDEO_STM32_DMA2D` enables the STM32 Chrom-Art Accelerator V4L2 mem2mem driver.
- Selected framework symbols include `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEOBUF2_DMA_CONTIG`, `VIDEO_V4L2_SUBDEV_API`, and `V4L2_MEM2MEM_DEV` as needed per driver.

## Control Flow
Kconfig selection happens before compilation. Each driver is `tristate`, depends on the relevant V4L driver class (`V4L_PLATFORM_DRIVERS` or `V4L_MEM2MEM_DRIVERS`), `VIDEO_DEV`, and either `ARCH_STM32` or `COMPILE_TEST`. If a symbol is built as a module, the help text names the resulting module where applicable.

## Dependencies
CSI, DCMI, and DCMIPP are platform camera drivers requiring V4L2 device support and device-tree probing; CSI and DCMI explicitly depend on `OF`, while DCMIPP depends on `VIDEO_DEV` and uses fwnode/media helpers through selected symbols. DMA2D depends on V4L mem2mem driver infrastructure and selects both DMA-contiguous vb2 memory and V4L2 mem2mem support.

## Integration Points
The local `Makefile` consumes these symbols to compile `stm32-csi.o`, `stm32-dcmi.o`, `stm32-dcmipp/`, and `stm32-dma2d.o`. The selected media/vb2/fwnode symbols line up with APIs used by the corresponding C files in this work item.

## Risks
Incorrect dependency coverage can surface as build failures in `COMPILE_TEST` configurations or hidden missing-symbol problems when a driver is selected as a module. The capture drivers depend on media-controller graph functionality; removing `MEDIA_CONTROLLER` selection would break their registration and link handling. DCMIPP uses subdevice userspace APIs, so dropping `VIDEO_V4L2_SUBDEV_API` would change its exposed ABI expectations.

## Test and Build Signals
Build signals are configuration combinations where each symbol is `y`, `m`, and disabled under `ARCH_STM32` and `COMPILE_TEST`. Expected outputs are object/module inclusion according to the local Makefile and no unresolved references to selected V4L2, media, fwnode, vb2, or mem2mem helpers.
