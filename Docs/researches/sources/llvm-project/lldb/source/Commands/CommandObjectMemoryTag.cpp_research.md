# Research: sources/llvm-project/lldb/source/Commands/CommandObjectMemoryTag.cpp

## Purpose

`CommandObjectMemoryTag.cpp` implements the nested `memory tag` command group. It provides explicit commands for reading allocation tags for a memory range and writing allocation tags starting at a target address.

## Important APIs and Data Structures

- Top-level nested command: `CommandObjectMemoryTag`, a `CommandObjectMultiword` with `read` and `write`.
- `CommandObjectMemoryTagRead` parses a required start address and optional end address.
- `CommandObjectMemoryTagWrite` parses a required start address, one or more tag values, and an optional end address through `OptionGroupTagWrite`.
- Generated option tables are included through `LLDB_OPTIONS_memory_tag_read` and `LLDB_OPTIONS_memory_tag_write`.
- Backend APIs include `Process::GetMemoryTagManager()`, `Process::GetMemoryRegions()`, `Process::ReadMemoryTags()`, `Process::WriteMemoryTags()`, `MemoryTagManager::GetLogicalTag()`, `MakeTaggedRange()`, `ExpandToGranule()`, and `GetGranuleSize()`.

## Control Flow

`memory tag read` validates one or two arguments, parses raw addresses, and defaults the end address to one byte past the start. It obtains the process tag manager, collects memory regions, extracts the logical tag from the original start address, then asks the ABI to strip non-address bits with `FixDataAddress()`. The tag manager constructs a checked, granule-aligned tagged range. The process reads allocation tags for that range, and the command prints the logical tag plus one allocation-tag line per granule, marking mismatches.

`memory tag write` validates a start address and at least one tag value, parses tag values as integers, obtains the tag manager and memory regions, strips non-address bits through the ABI, aligns the start down to a granule boundary, and chooses an end address from either `--end-addr` or the number of tags times granule size. It builds a tagged range and calls `Process::WriteMemoryTags()`.

The constructor renames the internal parsed objects to `memory tag read` and `memory tag write` before loading them, so command names and diagnostics match their full paths.

## Dependencies

This file depends on command parsing, generated option definitions, `OptionArgParser`, process memory-tag APIs, `ABI` address normalization, and `MemoryTagManager` range/tag semantics. It also uses `MemoryRegionInfos` so tag-range construction can validate tagged memory attributes.

## Integration Points

`CommandObjectMemory.cpp` registers `CommandObjectMemoryTag` as the `memory tag` subcommand. The command group integrates with architectures and platforms that expose memory tagging through `Process::GetMemoryTagManager()`, such as tagged-address ABIs. It also shares tag display semantics with `memory read` and `memory find` through the broader command suite.

## Risks

Address handling is subtle because user-supplied addresses can include logical tags and other non-address bits. The tag manager strips tag bits, but ABI fixing is still required for other metadata bits. Write alignment is also sensitive: an unaligned start must be expanded down before computing the final range, otherwise the command may write one more granule than intended. Unsupported processes must return clear errors from `GetMemoryTagManager()`.

## Test/Build Signals

Build signals include availability of generated memory-tag option tables and process memory-tag declarations. Behavioral signals include reading one granule by default, reading explicit ranges, mismatch annotation, rejecting invalid addresses/tag values, handling unsupported processes, writing tags with an explicit end address, writing tags by tag-count-derived range, and correct behavior on ABIs with non-address bits.
