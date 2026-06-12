# Research: sources/llvm-project/lldb/source/Core/Section.cpp

## Purpose

`Section.cpp` implements object-file section metadata and hierarchical section lists. It maps LLDB `SectionType` values to readable names, resolves file and load addresses through parent/child sections, reads section data, dumps sections, computes debug-info sizes, merges lists, and decodes JSON section descriptions.

## Important APIs and Data Structures

- `Section` stores module/object-file ownership, id, flags, type, parent link, name, file address, byte size, file offset/size, alignment, child `SectionList`, and permission/state bits.
- `SectionList` owns vectors of `SectionSP` and provides add, delete, replace, lookup by index/name/id/type/address, recursive dump, slide, merge, and debug-info size accounting.
- `JSONSection` and `llvm::json::fromJSON` parse section records and limited string-to-`SectionType` mappings.
- Address helpers include `GetFileAddress()`, `GetOffset()`, `GetLoadBaseAddress()`, `ResolveContainedAddress()`, and `ContainsFileAddress()`.

## Control Flow

A child section stores `m_file_addr` as an offset into its parent. `GetFileAddress()` recursively adds parent addresses, while `ResolveContainedAddress()` descends into the most specific child containing an offset and returns an `Address` for that section. `GetLoadBaseAddress()` first asks the parent and offset, then falls back to `Target::GetSectionLoadAddress()`.

`SectionList` lookups recurse into child lists where appropriate. `FindSectionContainingFileAddress()` prefers children before the parent and skips fake sections. `Dump()` chooses load or file addresses depending on whether a target has loaded sections, prints permissions and file metadata, and then recursively dumps children. `GetDebugInfoSize()` only counts leaf sections that `ContainsOnlyDebugInfo()` classifies as dedicated debug sections.

## Dependencies

The implementation depends on `Address`, `Module`, `ObjectFile`, `Target`, `SectionLoadList`, `FileSpec`, LLDB address/permission enums, LLVM formatting, and LLVM JSON mapping support.

## Integration Points

Object-file plugins create and populate `Section` and `SectionList` instances. Address resolution, module loading, disassembly, memory reads, debug-info accounting, and formatter-section loading all consume section metadata. The JSON support is an import path for externally described section layouts.

## Risks

Parent/child file-address arithmetic is subtle; sliding or resetting parent addresses can corrupt child resolution if offsets are misunderstood. `ContainsOnlyDebugInfo()` must stay aligned with new `SectionType` enum values or statistics can over/under-count debug data. Recursive lookups can return the first matching name/id and may be ambiguous in malformed section trees. JSON parsing currently accepts only a small set of section-type strings.

## Test/Build Signals

Build signals include object-file plugin compilation and enum exhaustiveness. Runtime signals include correct `image dump sections` output, file/load address resolution for nested sections, debug-info byte statistics, section data reads through `ObjectFile`, JSON section import tests, and formatter-section discovery for `eSectionTypeLLDBTypeSummaries` and `eSectionTypeLLDBFormatters`.
