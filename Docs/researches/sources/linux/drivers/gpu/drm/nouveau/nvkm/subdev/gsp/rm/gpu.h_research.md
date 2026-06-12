# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gpu.h

## Purpose
`gpu.h` defines the RM-facing GPU capability/class metadata used to instantiate display, usermode, FIFO, and engine objects under GSP-RM.

## Important APIs/Data Structures
`struct nvkm_rm_gpu` groups class IDs for display channels, usermode, FIFO channels, copy engines, graphics classes, decoder/encoder/OFA classes, and related helpers such as FIFO doorbell handles. It declares extern metadata tables including `tu1xx_gpu`, `ga100_gpu`, `ga1xx_gpu`, `ad10x_gpu`, `gh100_gpu`, `gb10x_gpu`, and `gb20x_gpu`.

## Control Flow
There is no executable flow. Constructors read this metadata to choose classes and object handles for RM allocations.

## Dependencies
It depends on `rm.h` for RM object/client structures and on NVIF class definitions in implementing files.

## Integration Points
GSP chip files store a pointer to one of these metadata tables in `nvkm_gsp_func.rm.gpu`; RM engine and display code consume it.

## Risks
Wrong class IDs cause RM allocation failures or mismatched engine objects. Metadata must track chip-family firmware capabilities.

## Test/Build Signals
Runtime signal is successful RM allocation of display, FIFO, CE, GR, NVDEC, NVENC, and related objects using the selected class table.
