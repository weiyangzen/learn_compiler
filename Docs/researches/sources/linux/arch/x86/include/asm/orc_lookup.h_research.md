# Research: sources/linux/arch/x86/include/asm/orc_lookup.h

## Purpose
Declares the lookup-table geometry used to accelerate ORC unwind-table searches for x86 text addresses.

## Important APIs/Data Structures
- `LOOKUP_BLOCK_ORDER` and `LOOKUP_BLOCK_SIZE` define the granularity of the address-to-ORC lookup blocks.
- `orc_lookup[]`, `orc_lookup_end[]`, `LOOKUP_START_IP`, and `LOOKUP_STOP_IP` expose the table and the text bounds it covers.

## Control Flow
- The comments document the search strategy: each block narrows the subset of `.orc_unwind` entries that need searching for an input address range.

## Dependencies
- Relies on linker symbols `_stext` and `_etext`, but suppresses those declarations under `LINKER_SCRIPT`.

## Integration Points
- Consumed by the ORC unwinder to speed up translation from an instruction pointer to the relevant unwind metadata.

## Risks
- The lookup block size is a performance/size tradeoff. Changing it affects unwind speed and ORC data footprint together.
- Because the table is bounded by text symbols, it must stay aligned with linker layout.

## Test/Build Signals
- The detailed comment about the chosen block size is itself a performance-tuning signal.
- Successful ORC stack unwinding across kernel text is the practical validation.
