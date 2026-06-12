# Research: sources/llvm-project/lldb/source/Commands/CommandObjectMemory.cpp

## Purpose

`CommandObjectMemory.cpp` implements LLDB's `memory` command family for reading, searching, writing, inspecting allocation history, querying memory regions, and delegating memory-tag operations. It is the command-line bridge from debugger expressions and options to target/process memory APIs.

## Important APIs and Data Structures

- Top-level command: `CommandObjectMemory`, a `CommandObjectMultiword` with `find`, `read`, `write`, `history`, `region`, and `tag`.
- `OptionGroupReadMemory` finalizes defaults for formats, byte sizes, counts, output-as-binary, type views, force reads, offsets, and language-specific type lookup.
- `CommandObjectMemoryRead` combines `OptionGroupFormat`, `OptionGroupReadMemory`, `OptionGroupOutputFile`, `OptionGroupValueObjectDisplay`, and `OptionGroupMemoryTag`.
- `CommandObjectMemoryFind::OptionGroupFindMemory` stores search expression/string, match count, and dump offset.
- `CommandObjectMemoryWrite::OptionGroupWriteMemory` stores an input `FileSpec` and file offset.
- `CommandObjectMemoryRegion::OptionGroupMemoryRegion` stores `--all` state and tracks `m_prev_end_addr` for repeat traversal.
- Helper functions `EvaluateExpression()` and `CopyExpressionResult()` convert expression results into byte patterns for `memory find`.

## Control Flow

`memory read` validates zero, one, or two address arguments, with zero arguments repeating from `m_next_addr`. If `--type` is supplied, it normalizes a C/C++ type spelling, finds a `TypeSP` or persistent expression type, applies pointer/reference modifiers, and reads memory as `ValueObjectMemory`. Otherwise it finalizes format defaults, computes total byte size, evaluates start/end addresses, enforces `target.max-memory-read-size` unless forced, and reads through `Target::ReadMemory()` or `Target::ReadCStringFromMemory()`. Output is either binary file data, formatted file text, value-object dumps, or `DumpDataExtractor()` output with optional memory tag display.

`memory find` parses low/high addresses, builds a search pattern from either a string or evaluated expression result, then loops through `Process::FindInMemory()` until the requested count is exhausted or no further matches are found. It dumps 32 bytes around each match using `DumpDataExtractor()`.

`memory write` either writes bytes from an input file or parses command values according to the selected format. Integer formats are range-checked against item size before being serialized into a binary `StreamString`; C string and character formats write directly. Final writes go through `Process::WriteMemory()`.

`memory history` resolves a raw address, finds a `MemoryHistory` plugin for the process, and prints returned history threads. `memory region` queries `Process::GetMemoryRegionInfo()` for one address, repeats from the previous region end, or emulates full address-space traversal for `--all`, then formats permissions, names, memory tagging, shadow stack, protection-key, and dirty-page data.

## Dependencies

The file depends on LLDB command infrastructure, generated memory option tables, target/process APIs, `Target::ReadMemory()`, `Process::ReadMemory()`, `WriteMemory()`, `FindInMemory()`, memory history plugins, memory region metadata, `ABI` address/per-protection-key helpers, symbol/type lookup, expression evaluation, `ValueObjectMemory`, and data formatting utilities such as `DataExtractor` and `DumpDataExtractor()`.

## Integration Points

This command group integrates the interpreter with target memory access, expression evaluation, persistent expression types, symbol-file type lookup, file I/O for memory dump/write, memory tag display options, memory history plugins, and platform/ABI-specific memory-region metadata. The nested `tag` command is provided by `CommandObjectMemoryTag`.

## Risks

The read path has several sensitive interactions: repeat state must preserve prior options only when no new options were set, large reads must respect target limits, C strings need null-termination safeguards, and typed memory display depends on valid compiler types and byte sizes. `memory write` must serialize values in process byte order and reject values that do not fit. `memory region --all` must stop at the end of valid address space, including ABI-fixed addresses with non-address bits. File-backed output and input need careful handling of partial writes/reads and path resolution.

## Test/Build Signals

Build signals include successful generation of `memory_read`, `memory_find`, `memory_write`, and `memory_region` option tables. Behavioral signals include formatted reads across all common formats, repeat `memory read`, typed reads from debug info and persistent declarations, binary output files, forced large reads, string searches and expression-pattern searches, writes from literals and files, memory history plugin absence/presence handling, region repeat traversal, `--all` traversal termination, and memory tag display interoperability.
