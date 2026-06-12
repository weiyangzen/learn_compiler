# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is.h

## Purpose
This header defines the main FIMC-IS driver state, memory layout constants, firmware/setfile names and limits, clock indices, state bits, autofocus/lock enums, mailbox command structs, configuration structures, MMIO accessors, and public FIMC-IS core prototypes.

## Important APIs/data structures
Major definitions include `FIMC_IS_DRV_NAME`, firmware and setfile filenames, CPU memory size and offsets, debug/shared region offsets, firmware size constraints, clock index enum, driver state-bit enum, AF/AE/AWB state enums, `struct fimc_is_firmware`, `struct fimc_is_memory`, `struct i2h_cmd`, `struct h2i_cmd`, `struct fimc_is_setfile`, `struct chain_config`, and the central `struct fimc_is`.

## Control flow
Inline helpers provide lightweight control flow: `fimc_isp_to_is()` converts ISP subdev state to the owning FIMC-IS object, `__get_curr_is_config()` returns the active scenario config, `fimc_is_mem_barrier()` wraps a memory barrier before firmware communication, `fimc_is_set_param_bit()` marks pending parameter blocks, and MMIO accessors read/write MCUCTL and PMU registers.

## Dependencies
It includes Linux barrier, clock, device, platform, size, spinlock, type, vb2, and V4L2 control headers, plus FIMC ISP, command, sensor, parameter, and register headers.

## Integration points
All FIMC-IS implementation files share this header. It connects firmware memory, ISP subdev state, sensor metadata, setfile metadata, register access, parameter configuration, and interrupt wait queues into one driver object.

## Risks
Constants define fixed firmware ABI offsets into coherent memory; wrong values break firmware loading, debugfs log access, or shared-parameter layout. `fimc_is_set_param_bit()` writes only `p_region_index[0]` through `set_bit()` on the first word, relying on contiguous words for higher bits. Public state bits are shared between IRQ and process contexts and must be manipulated with appropriate locking/wakeup discipline.

## Test/build signals
Build signals include type/prototype consistency across the FIMC-IS composite object. Runtime signals include correct firmware memory mapping, parameter bit propagation, MMIO register access, wait-queue wakeups from IRQs, and stable ISP subdev access through `fimc_isp_to_is()`.
