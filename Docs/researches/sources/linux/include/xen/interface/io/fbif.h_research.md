# Research: sources/linux/include/xen/interface/io/fbif.h

## Purpose
This header defines the legacy Xen virtual framebuffer shared-page ABI. It provides fixed in/out event rings, framebuffer geometry metadata, and a page-directory array for the framebuffer memory.

## Important APIs/Data Structures
Frontend-to-backend events are `XENFB_TYPE_UPDATE` with `struct xenfb_update` and `XENFB_TYPE_RESIZE` with `struct xenfb_resize`; both are stored in `union xenfb_out_event`. Backend-to-frontend events use `union xenfb_in_event`, though no concrete in events are defined. Ring macros define sizes, offsets, lengths, and indexed accessors. `struct xenfb_page` contains ring indexes, geometry (`width`, `height`, `line_length`, `mem_length`, `depth`), and `pd[256]` page-directory entries.

## Control Flow
The frontend and backend share one page. Producers append fixed-size events to the relevant ring and advance producer indexes; consumers drain and advance consumer indexes. Update events are sent only when backend requests them, and resize support is backend-advertised.

## Dependencies
The header requires fixed-width integer types and `unsigned long` layout agreement for the page directory. Kernel-only default resolution macros are exposed under `__KERNEL__`.

## Integration Points
It integrates with XenStore feature flags such as `feature-update`, `request-update`, and `feature-resize`, with framebuffer memory grants represented through the page directory, and with the keyboard interface, which references default resolution values.

## Risks
The page directory uses `unsigned long`, so ABI protocol negotiation must account for architecture width. Unknown out events are errors, while unknown in events should be ignored. Fixed ring offsets and event sizes must remain stable.

## Test/Build Signals
Build signals include fixed ring macro arithmetic and struct layout. Runtime signals include framebuffer mapping, geometry update handling, update-event negotiation, resize-event processing, and ring wrap-around behavior.
