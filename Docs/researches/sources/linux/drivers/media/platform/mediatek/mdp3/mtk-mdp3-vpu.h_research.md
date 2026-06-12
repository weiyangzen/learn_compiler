# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.h

## Purpose
Declares the MDP3 firmware IPI protocol and VPU device state. It is the public header for the MDP3 core and mem2mem paths to initialize, use, and free the SCP/VPU planning engine.

## Important APIs/Data Structures
`enum mdp_ipi_result` mirrors firmware status/error values. `struct mdp_ipi_init_msg` and `struct mdp_ipi_deinit_msg` are packed IPI payloads carrying driver cookie and work-buffer metadata. `struct mdp_vpu_dev` stores SCP handle, completion, shared param/work/config buffers and DMA addresses, sizes, lock pointer, and last status. Public functions cover shared-memory free, init/deinit, and frame processing.

## Control Flow
The header defines the state consumed by `mtk-mdp3-vpu.c`: firmware callbacks recover `mdp_vpu_dev` through the `drv_data` cookie, update `status`, and complete `ipi_acked`; callers then inspect the returned status through the wrapper functions.

## Dependencies
Includes Linux platform-device types and `mtk-img-ipi.h` for frame parameter structures. The implementation additionally depends on SCP and remoteproc APIs.

## Integration Points
Embedded in `struct mdp_dev` from `mtk-mdp3-core.h`. M2M job construction reads `vpu.config` after `mdp_vpu_process`, while core lifetime code owns init/deinit and cleanup.

## Risks
The IPI message structures are packed firmware ABI. `work_addr` fields are 32-bit while DMA addresses are stored as `dma_addr_t`, so platform addressability assumptions matter. `lock` is an external pointer and must be initialized before processing.

## Test/Build Signals
Build signal is consistent declaration/definition matching with `mtk-mdp3-vpu.c`. Runtime signal is stable VPU init/deinit around streaming and successful frame processing with status `MDP_IPI_SUCCESS`.
