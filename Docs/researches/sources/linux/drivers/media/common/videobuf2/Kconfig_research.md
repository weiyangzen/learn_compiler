# Research: sources/linux/drivers/media/common/videobuf2/Kconfig

## Purpose

This Kconfig fragment declares the selectable Videobuf2 components used by media drivers. It does not expose prompts in this file; instead, other driver Kconfig entries select these symbols when they need the corresponding buffer queue core, V4L2 glue, memory operation helpers, allocator backend, or DVB helper.

## Important APIs and Data Structures

- `VIDEOBUF2_CORE`: tristate core Videobuf2 support; selects `DMA_SHARED_BUFFER`.
- `VIDEOBUF2_V4L2`: tristate V4L2-facing Videobuf2 support.
- `VIDEOBUF2_MEMOPS`: tristate common memory operations support.
- `VIDEOBUF2_DMA_CONTIG`: tristate contiguous DMA allocator backend; selects core, memops, and `DMA_SHARED_BUFFER`.
- `VIDEOBUF2_VMALLOC`: tristate vmalloc allocator backend; selects core, memops, and `DMA_SHARED_BUFFER`.
- `VIDEOBUF2_DMA_SG`: tristate scatter-gather DMA allocator backend; selects core and memops.
- `VIDEOBUF2_DVB`: tristate DVB integration helper; selects core.

## Control Flow

Kconfig resolution is declarative. A media driver selects one or more Videobuf2 symbols, then Kconfig propagates the `select` dependencies. For example, selecting `VIDEOBUF2_DMA_CONTIG` also enables `VIDEOBUF2_CORE`, `VIDEOBUF2_MEMOPS`, and `DMA_SHARED_BUFFER`. The resulting symbol values drive the Makefile object selection for the Videobuf2 directory.

## Dependencies

- Depends on the wider kernel Kconfig system and symbols such as `DMA_SHARED_BUFFER`.
- Pairs directly with the local `Makefile`, whose `obj-$(CONFIG_...)` entries build the objects associated with these symbols.
- The symbols are intended to be selected by media drivers rather than manually configured here because no user-facing prompt strings are provided.

## Integration Points

- Driver Kconfig files select these symbols to pull in the needed Videobuf2 implementation pieces.
- The local `Makefile` consumes these `CONFIG_VIDEOBUF2_*` values to include `videobuf2-common.o`, allocator backends, V4L2 glue, DVB glue, and memory helpers.
- `VIDEOBUF2_CORE` indirectly includes `frame_vector.o` as part of `videobuf2-common.o`.

## Risks

- Because the entries are promptless, missing `select` statements in consumers can silently omit required objects until link or runtime build failures show up.
- `select` bypasses dependency prompts, so misuse in external Kconfig fragments can force symbols on without full context.
- `VIDEOBUF2_V4L2` does not select `VIDEOBUF2_CORE` in this file, so consumers must ensure the full symbol set they need is selected elsewhere.
- Backends differ in whether they select `DMA_SHARED_BUFFER`; changing these relationships can affect dma-buf import/export availability.

## Test and Build Signals

- Kconfig build signal is that selected media drivers produce the expected `CONFIG_VIDEOBUF2_*` values.
- Makefile build signal is that enabling each symbol builds the expected object listed in `drivers/media/common/videobuf2/Makefile`.
- Link signal is absence of unresolved Videobuf2 symbols when drivers select allocator, V4L2, or DVB support.
- Configuration matrix checks should include core only, each allocator backend, V4L2 integration, and DVB integration.
