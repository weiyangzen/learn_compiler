# Research: sources/libunwind/include/remote.h

## Purpose
This header provides inline helper functions for reading naturally aligned values from local or remote memory. It is a narrow but critical bridge between raw address-space accessors and higher-level ELF/DWARF parsing logic.

## Important APIs/Data Structures
- Inline fetchers: `fetch8`, `fetch16`, `fetch32`, `fetchw`.
- Macro `WSIZE` in the remote-access path.

## Control Flow
- Under `UNW_LOCAL_ONLY`, each fetch dereferences the address directly and advances the cursor.
- Otherwise, each helper calls `a->access_mem`, handles alignment checks, extracts the requested byte/halfword/word from the fetched machine word, and advances the cursor.
- Endianness-specific shifting is selected with `UNW_BYTE_ORDER`.

## Dependencies
- Depends on `unw_addr_space_t`, `unw_accessors_t`, `unw_word_t`, `UNW_EINVAL`, and byte-order definitions supplied through broader libunwind headers.

## Integration Points
- Used by remote ELF/DWARF readers and other code that must parse target memory via accessor callbacks.
- Complements `dwarf_i.h`, which performs similar typed reads at the DWARF layer.

## Risks
- Assumes natural alignment; callers that violate the contract will get errors or incorrect reads.
- Endianness and word-size handling are fundamental correctness points for all remote parsers.

## Test/Build Signals
- Signals are runtime: successful remote parsing of ELF/DWARF metadata and correct cross-endian or cross-word-size behavior where supported.
- Header changes would affect many parsers because the helpers are inline.
