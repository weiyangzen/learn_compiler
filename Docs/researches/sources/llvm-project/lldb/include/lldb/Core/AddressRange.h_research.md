# Research: sources/llvm-project/lldb/include/lldb/Core/AddressRange.h

## Purpose
Declares a range built from a base `Address` and byte size. It provides containment, extension, dumping, and description helpers for section-offset, file-address, and load-address ranges.

## Important APIs/Data Structures
`AddressRange` stores `Address m_base_addr` and `lldb::addr_t m_byte_size`. APIs include constructors from section/offset, file address, or `Address`; `Clear`, `IsValid`, `Contains`, `ContainsFileAddress`, `ContainsLoadAddress`, `Extend`, `Dump`, `DumpDebug`, base/size getters and setters, `GetDescription`, equality, and `MemorySize`. `AddressRanges` is a forward-declarable vector wrapper.

## Control Flow
Symbol/debug components create ranges for functions, blocks, line tables, variables, and memory regions. Consumers test containment in the representation appropriate to their context: section-offset, file, or live load address.

## Dependencies
Depends on `Address`, LLDB address types, `SectionList`, `Target`, and `Stream`.

## Integration Points
Used by `AddressResolver`, line-entry ranges, source/symbol contexts, and breakpoint/watchpoint range reasoning. `AddressRangeListImpl` wraps vectors of these ranges for SB APIs.

## Risks
Containment depends on using the correct address domain. Extending ranges assumes overlap/contiguity on the right side, so callers should not use it as a general merge for arbitrary sorted ranges.

## Test/Build Signals
Range containment tests, line-table/function range tests, load-address resolution tests, and dump-format tests exercise this header.
