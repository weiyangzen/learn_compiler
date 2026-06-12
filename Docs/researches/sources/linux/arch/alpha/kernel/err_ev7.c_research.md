# Research: sources/linux/arch/alpha/kernel/err_ev7.c

## Purpose
This file implements EV7-family machine-check collection and PAL subpacket registration. It knows how to gather the nested EV7 logout-frame subpackets, annotate known packet layouts, and dispatch PAL-class packets through the generic `err_common.c` registry.

## Important APIs/Data Structures
- `ev7_collect_logout_frame_subpackets()`: walks a logout frame and fills an `ev7_lf_subpackets` structure with pointers to EV7 processor, RBOX, ZBOX, IO, and environmental packets.
- `ev7_machine_check()`: generic EV7 machine-check entry point that prints a banner, lets the generic subpacket parser handle the frame, and releases the logout frame.
- Annotation arrays such as `el_ev7_processor_subpacket_annotation`, `el_ev7_zbox_subpacket_annotation`, `el_ev7_rbox_subpacket_annotation`, and `el_ev7_io_subpacket_annotation`.
- `ev7_process_pal_subpacket()`: handler for `EL_CLASS__PAL` packets, with special logic for logout-frame packets.
- `ev7_pal_subpacket_handler` and `ev7_register_error_handlers()`: registration objects that connect EV7 packet types to `err_common.c`.

## Control Flow
`ev7_machine_check()` synchronizes the CPU, switches to a critical prefix, prints whether the vector is correctable or uncorrectable, and hands the root subpacket to `el_process_subpacket()`. PAL logout processing is handled by the registered `ev7_process_pal_subpacket()`, which prints high-level logout metadata and then recursively processes contained subpackets. `ev7_collect_logout_frame_subpackets()` is a parallel helper for platform-specific handlers such as Marvel: it validates the expected header/PAL packet nesting, then iterates all PAL subpackets and stores typed pointers for later specialized analysis. Registration during init installs both annotation tables and the PAL-class handler.

## Dependencies
- EV7 packet definitions from `<asm/err_ev7.h>` and common error infrastructure from `<asm/err_common.h>`.
- Shared registry/dump functions from `"err_impl.h"` and `err_common.c`.
- SMP and low-level helpers from `<asm/io.h>`, `<asm/hwrpb.h>`, and `<asm/smp.h>`.

## Integration Points
- `err_marvel.c` depends on `ev7_collect_logout_frame_subpackets()` and delegates unknown vectors back to `ev7_machine_check()`.
- The generic subpacket framework in `err_common.c` consumes the registered annotations and `ev7_pal_subpacket_handler`.
- Exposed through `err_impl.h` as the EV7-family base handler.

## Risks
- Packet collection is strict about class/type nesting; unexpected firmware packet ordering causes the helper to return `NULL`.
- The collector stores raw pointers into the logout buffer, so lifetime depends on the PAL-provided frame staying valid until handlers finish.
- Unknown PAL packet types abort collection for platform-specific handlers even if later packets were usable.
- Annotation tables are descriptive only; stale labels can mislead debugging without affecting control flow.

## Test/Build Signals
- Build signals: registers EV7 handler symbols and annotation tables used by other Alpha error files.
- Runtime signals: EV7 machine-check banners, printed logout metadata, and annotated PAL packet dumps.
- There are no isolated tests; validation is correct subpacket registration and successful decoding on EV7/Marvel-style machine-check frames.
