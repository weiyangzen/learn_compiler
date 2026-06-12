# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/define_events.h

## Purpose
This header materializes one `hyp_event_id` object per hyp trace event definition so nVHE tracing can keep enable bits and IDs in a dedicated linker section.

## Important APIs/Data Structures
- Redefines `HYP_EVENT(...)` to emit `struct hyp_event_id hyp_event_id_<name>` into `.hyp.event_ids.<name>`.
- Includes the multi-read event list from `asm/kvm_hypevents.h`.

## Control Flow
- The header temporarily rebinds the `HYP_EVENT` macro, includes the master event list, and then undefines the temporary form.

## Dependencies
- Depends on the event declarations in `asm/kvm_hypevents.h`.

## Integration Points
- `nvhe/events.c` indexes the linker-defined `__hyp_event_ids_start`/`end` array produced from these objects.
- `nvhe/trace.h` expects matching `hyp_event_id_<name>` symbols.

## Risks
- Any mismatch between event list ordering and consumer indexing breaks event enablement.

## Test/Build Signals
- Build/link correctness is the main signal; section layout problems show up as missing symbols or broken event indexing.
