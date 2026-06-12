# Research: sources/linux/drivers/media/platform/amphion/Kconfig

## Purpose

This Kconfig file declares the NXP Amphion VPU codec driver option. It describes a V4L2 driver for Amphion VPU IP containing Windsor encoder and Malone decoder blocks on NXP MXC 8Q-class SoCs.

## Important APIs/Data Structures

- `comment "Amphion drivers"` groups the option in the media platform configuration menu.
- `config VIDEO_AMPHION_VPU` is a tristate option labeled "Amphion VPU (Video Processing Unit) Codec IP".
- Dependencies are `V4L_MEM2MEM_DRIVERS`, `ARCH_MXC || COMPILE_TEST`, `MEDIA_SUPPORT`, and `VIDEO_DEV && MAILBOX`.
- The option selects `MEDIA_CONTROLLER`, `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, and `VIDEOBUF2_VMALLOC`.

## Control Flow

- Kconfig exposes the option only when memory-to-memory V4L2 infrastructure, media support, video device support, mailbox support, and the architecture/compile-test condition are met.
- Enabling the option drives the local Makefile rule that builds the `amphion-vpu` composite object.
- Selected media, mem2mem, and vb2 helpers match the subsystem requirements implied by the object list in the Makefile.

## Dependencies

- Requires mailbox support because the VPU driver communicates with firmware or hardware through mailbox-backed messaging.
- Depends on NXP MXC architecture or compile-test mode.
- Selects both DMA-contiguous and vmalloc vb2 allocators, indicating different queue or metadata paths in the full driver.
- Depends on V4L2 mem2mem support for encode/decode queues.

## Integration Points

- Integrates with `sources/linux/drivers/media/platform/amphion/Makefile` through `CONFIG_VIDEO_AMPHION_VPU`.
- The help text maps driver functionality to Windsor encoder and Malone decoder components.
- The built composite driver includes encoder, decoder, VPU core, messaging, RPC, helper, color, and debug objects listed by the Makefile.

## Risks

- This file only describes build-time dependencies; firmware availability, mailbox channels, SoC-specific resources, and codec capabilities are runtime concerns outside this file.
- Compile-test can catch API drift but cannot validate encoder/decoder firmware messaging.
- The broad object list means missing one selected helper dependency would surface as link or compile failures rather than Kconfig errors.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_AMPHION_VPU=m` or `y` should build the full `amphion-vpu` composite object.
- Dependency signal: Kconfig should select media-controller, V4L2 mem2mem, and both vb2 allocators.
- Runtime signal: on supported NXP MXC hardware, the driver should expose V4L2 mem2mem codec devices for the Windsor and Malone blocks.
