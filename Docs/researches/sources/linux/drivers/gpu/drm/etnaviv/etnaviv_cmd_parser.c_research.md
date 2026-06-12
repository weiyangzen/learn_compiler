# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_cmd_parser.c

## Purpose
This file validates user-submitted Etnaviv command streams before execution. It restricts command opcodes and ensures writes to sensitive GPU state are accompanied by expected relocations.

## Important APIs/Data Structures
The exported local APIs are `etnaviv_validate_init` and `etnaviv_cmd_validate_one`. Internal state includes `struct etna_validation_state`, `etnaviv_sensitive_states[]`, the global `etnaviv_states` bitmap, and `cmd_length[32]`. The parser consumes `struct drm_etnaviv_gem_submit_reloc` arrays sorted by submit offset.

## Control Flow
At module initialization, `etnaviv_validate_init` marks sensitive register ranges in the bitmap. Validation walks the command buffer word by word, decodes the high-bit opcode, calculates packet length for `LOAD_STATE`, `DRAW_2D`, and whitelisted fixed-length commands, and rejects unknown opcodes. For load-state packets it scans touched register offsets against the sensitive bitmap; each sensitive write must line up with a relocation at the corresponding command-buffer offset. The final bounds check rejects packets that overrun the submitted size.

## Dependencies
The parser depends on generated command-stream field macros, Etnaviv GPU device logging, GEM submit relocation UAPI structures, Linux bitmaps, and the init path in `etnaviv_drv.c`.

## Integration Points
`etnaviv_init` calls `etnaviv_validate_init`. Submit handling calls `etnaviv_cmd_validate_one` before queueing commands to the GPU. The relocation logic integrates with GEM submit processing, which applies object addresses to sensitive state slots.

## Risks
The security boundary depends on accurate sensitive register coverage, sorted relocations, and correct command length calculation. Missing an opcode length or state range can allow unsafe register writes; over-restricting can reject valid userspace. Warning paths advance stale relocations for non-sensitive states, so malformed relocation ordering can affect diagnostics.

## Test/Build Signals
Build signals include UAPI relocation definitions and XML field macros. Runtime signals include rejection of unknown opcodes, rejection of sensitive loads without relocations, rate-limited warnings for restricted states, and successful validation of known-good command streams.
