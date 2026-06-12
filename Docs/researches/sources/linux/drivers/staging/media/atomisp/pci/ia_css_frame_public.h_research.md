# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_frame_public.h

## Purpose
This file defines frame planes, frame info, crop/delay metadata, and frame allocation/initialization helpers.

## Important APIs/Data Structures
Directly visible functions are `ia_css_frame_allocate`, `ia_css_frame_init_from_info`, `ia_css_frame_allocate_from_info`, `ia_css_frame_free`, `ia_css_frame_get_info`. Directly visible data structures, enums, or typedefs are `ia_css_bayer_order`, `ia_css_frame_plane`, `ia_css_frame_binary_plane`, `ia_css_frame_yuv_planes`, `ia_css_frame_nv_planes`, `ia_css_frame_rgb_planes`, `ia_css_frame_plane6_planes`, `ia_css_crop_info`, `ia_css_frame_info`, `ia_css_frame_delay`, `ia_css_frame`. Notable macros include `__IA_CSS_FRAME_PUBLIC_H`, `IA_CSS_BAYER_ORDER_NUM`, `IA_CSS_BINARY_DEFAULT_FRAME_INFO`, `vb_to_frame(vb2)`, `DEFAULT_FRAME`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `media/videobuf2-v4l2.h`, `type_support.h`, `ia_css_err.h`, `ia_css_types.h`, `ia_css_frame_format.h`, `ia_css_buffer.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
