# Research: sources/linux/drivers/crypto/ccree/cc_lli_defs.h

## Purpose
This header defines the layout and packing helpers for CryptoCell linked-list items used by MLLI/DLLI-style buffer mapping. It formalizes per-entry size, address split, and list capacity constraints for scatter-gather operations.

## Important APIs/Data Structures
- Size/capacity constants:
  - `DLLI_SIZE_BIT_SIZE`
  - `CC_MAX_MLLI_ENTRY_SIZE`
  - `LLI_MAX_NUM_OF_DATA_ENTRIES`
  - `LLI_MAX_NUM_OF_ASSOC_DATA_ENTRIES`
  - `MAX_NUM_OF_TOTAL_MLLI_ENTRIES`
  - `LLI_ENTRY_WORD_SIZE` / `LLI_ENTRY_BYTE_SIZE`
- Bit layout constants for the two-word LLI format:
  - `LLI_WORD0_OFFSET`, `LLI_LADDR_BIT_*`
  - `LLI_WORD1_OFFSET`, `LLI_SIZE_BIT_*`, `LLI_HADDR_BIT_*`
- Inline packers:
  - `cc_lli_set_addr`
  - `cc_lli_set_size`

## Control Flow
- There is no standalone execution path. Callers allocate an LLI buffer, then fill each two-word entry by writing the low address, optional high address, and byte count through the two inline helpers.
- These entries are later referenced by descriptor builders that switch the hardware into `DMA_MLLI` mode.

## Dependencies
- Uses Linux integer types and `FIELD_PREP`; consumers need the surrounding buffer-manager logic to allocate and populate the actual tables.
- `CONFIG_ARCH_DMA_ADDR_T_64BIT` controls whether the upper address bits are emitted into word 1.

## Integration Points
- Intended for the buffer-mapping path that prepares `struct mlli_params` consumed by `cc_hash.c` and other ccree engines through `cc_set_desc`.
- Complements `cc_hw_queue_defs.h`, which uses `DMA_MLLI` descriptors to point at the SRAM-copied list generated from these entry encodings.

## Risks
- The entry size field is only 16 bits; oversize fragments must be split correctly by callers or the hardware will receive truncated lengths.
- 64-bit DMA systems depend on the high-address packing branch being exercised and correct.
- Capacity constants constrain how many SG fragments the higher layers can support without fallback or request rejection.

## Test/Build Signals
- Build signal is limited to successful inclusion in buffer-manager code.
- Runtime signal comes from large scatter-gather hashing or cipher requests that force MLLI use rather than the simple DLLI path.
- 64-bit DMA and fragmented-buffer test cases are the most useful coverage for this header.
