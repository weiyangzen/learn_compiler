# Research: sources/linux/arch/alpha/kernel/err_common.c

## Purpose
This file provides shared Alpha machine-check and console-data-log infrastructure. It implements logout-frame dumping, generic subpacket traversal, annotation/handler registration, and replay of firmware-persisted console error logs from previous boots.

## Important APIs/Data Structures
- Global `err_print_prefix`: shared printk prefix used by platform-specific error decoders.
- `mchk_dump_mem()` and `mchk_dump_logout_frame()`: generic raw dump helpers.
- Linked lists `subpacket_handler_list` and `subpacket_annotation_list`: dynamic registries for class-specific subpacket parsers and human-readable annotations.
- `el_process_subpacket()`, `el_process_subpackets()`, `el_process_header_subpacket()`: core recursive/logical traversal of error-log packet streams.
- `el_annotate_subpacket()`: dumps one subpacket with registered field labels.
- `cdl_check_console_data_log()` and `cdl_process_console_data_log()`: replay persisted console logs from HWRPB per-CPU state.
- Registration APIs `cdl_register_subpacket_annotation()` and `cdl_register_subpacket_handler()`.

## Control Flow
Subpacket processing starts at `el_process_subpacket()`: header packets go through `el_process_header_subpacket()`, termination packets stop traversal, and all other classes consult the registered handler list. Header processing identifies frame type, prints timestamps where present, then iterates the contained subpackets. Console-data-log replay walks every processor slot in `hwrpb`, maps any saved log area through `IDENT_ADDR`, processes packets until termination, then clears the firmware pointer so the console can discard the old log on the next restart. Registration functions append handlers/annotations while rejecting duplicate class/type or class registrations.

## Dependencies
- Error-log structures from `<asm/err_common.h>`.
- HWRPB/per-CPU layout from `<asm/hwrpb.h>`.
- Alpha addressing/SMP helpers from `<asm/io.h>` and `<asm/smp.h>`.
- Public declarations in `"err_impl.h"` and platform hooks registered by `err_ev7.c`, `err_titan.c`, and similar files.

## Integration Points
- This is the shared parser layer consumed by `err_ev7.c`, `err_marvel.c`, and `err_titan.c`.
- Registration APIs let platform-specific files contribute subpacket decoders and annotations during init.
- Console-data-log replay is a boot-time integration point with firmware/HWRPB state.
- Raw dump helpers are used when platform decoders cannot fully classify an error.

## Risks
- Registration is append-only and minimally validated; conflicting class ownership is caught only at registration time.
- Parser behavior depends on correct frame lengths and packet counts from firmware data structures.
- Console log replay dereferences physical console log addresses through identity mappings; corrupted firmware state could produce unsafe parsing.
- Unknown packet classes abort traversal with diagnostics, which is safe but can hide later packets in a malformed frame.

## Test/Build Signals
- Build signals: exports a stable set of parser/registration symbols referenced throughout the Alpha error-handling code.
- Runtime signals: console-data-log banners, annotated subpacket dumps, and duplicate registration warnings.
- No standalone tests are present; validation is by successful platform handler registration and readable machine-check/frame dumps.
