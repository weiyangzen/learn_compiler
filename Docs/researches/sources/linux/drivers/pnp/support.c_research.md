# Research: sources/linux/drivers/pnp/support.c

## Purpose
Provides common PnP support helpers for active-state inference, EISA ID formatting, resource type naming, and debug rendering of current resources and options.

## Important APIs/Data Structures
Key functions are `pnp_is_active`, `pnp_eisa_id_to_string`, `pnp_resource_type_name`, `dbg_pnp_show_resources`, `pnp_option_priority_name`, and `dbg_pnp_show_option`. The code operates on `struct pnp_dev`, `struct pnp_option`, `struct resource`, `pnp_irq_mask_t`, and typed option payloads for I/O, memory, IRQ, and DMA.

## Control Flow
`pnp_is_active` checks whether the first port, memory, IRQ, and DMA resources all look absent and otherwise reports the device active. EISA ID conversion performs the compressed vendor-character decode plus four hexadecimal digits. Debug helpers build readable strings from resource flags, option dependency/priority metadata, ranges, alignments, sizes, IRQ bitmaps, and DMA masks.

## Dependencies
The file depends on `<linux/pnp.h>`, character/hex helpers, bitmap helpers, PnP option macros from `base.h`, and the exported resource helpers implemented in `resource.c`.

## Integration Points
Protocol drivers and PnP core code use these helpers for diagnostics and for compatibility behavior around active devices. The debug functions are called from resource registration and manager flows to expose firmware-provided choices.

## Risks
The active-state heuristic is explicitly imperfect because disabled flows only clear auto-assigned resources. Debug buffers are bounded at 128 bytes, so very large option descriptions can truncate. The EISA conversion intentionally preserves a historical six-bit first-character quirk, which is compatibility-sensitive.

## Test/Build Signals
Build signals are normal PnP core compilation. Tests should cover known EISA IDs, inactive resource combinations, debug output for independent/dependent option sets, empty IRQ/DMA masks, optional IRQ flags, and unknown resource type handling.
