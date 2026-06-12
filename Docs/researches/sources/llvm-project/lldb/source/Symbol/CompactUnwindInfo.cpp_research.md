# Research: sources/llvm-project/lldb/source/Symbol/CompactUnwindInfo.cpp

## Purpose
`CompactUnwindInfo.cpp` parses Mach-O compact unwind sections and converts matching per-function encodings into LLDB `UnwindPlan` rows. It is an unwind-plan provider for Apple-style compact unwind metadata and intentionally returns false for cases that should fall through to DWARF CFI or other unwind sources.

## Important APIs/data structures
- `CompactUnwindInfo::GetUnwindPlan()` is the public entry point; it validates the section, finds the compact unwind record for an address, sets valid address ranges, and dispatches to an architecture-specific plan builder.
- `ScanIndex()` lazily reads the compact unwind section, including encrypted-section handling through a live `Process`, and fills `m_indexes` with first-level index entries.
- `GetCompactUnwindInfoForFunction()` resolves first- and second-level page records, common/page-specific encodings, LSDA addresses, personality pointers, and valid range offsets.
- `BinarySearchRegularSecondPage()` and `BinarySearchCompressedSecondPage()` find the function entry inside second-level unwind pages.
- `CreateUnwindPlan_x86_64()`, `CreateUnwindPlan_i386()`, `CreateUnwindPlan_arm64()`, and `CreateUnwindPlan_armv7()` translate compact encoding bits into CFA and saved-register rules.
- Local constants mirror `<mach-o/compact_unwind_encoding.h>` and define architecture-specific mode, register, stack-size, LSDA, personality, and DWARF fallback bits.

## Control flow
The top-level call first checks `IsValid()`, which triggers `ScanIndex()` behind a mutex if the section has not been read. `ScanIndex()` reads section data from the object file or from process memory for encrypted sections, validates header offsets, records first-level index entries, and marks the index state as yes or no. `GetCompactUnwindInfoForFunction()` calculates the object-relative function offset, lower-bounds into the first-level index, rejects sentinel entries, parses the second-level page format, and looks up LSDA/personality metadata when the encoding says they exist. Once an encoding is available, `GetUnwindPlan()` picks the target architecture and calls the corresponding `CreateUnwindPlan_*` routine. Those builders set common plan metadata, decode frame or frameless modes, append one `UnwindPlan::Row`, and return false for unsupported DWARF-mode or known-bad encodings.

## Dependencies
The file depends on `ObjectFile`, `Section`, `SectionList`, `Address`, `AddressRange`, `Target`, `Process`, `DataExtractor`, `DataBufferHeap`, `ArchSpec`, `UnwindPlan`, LLDB logging, and LLVM bit utilities. It also relies on architecture triples and on Mach-O compact unwind layout conventions, even though the constants are locally defined.

## Integration points
`FuncUnwinders` asks `UnwindTable::GetCompactUnwindInfo()` for this provider and caches successful compact unwind plans for continuous functions. The returned `UnwindPlan` participates in LLDB stack unwinding alongside object-file CFI, symbol-file unwind info, `.eh_frame`, `.debug_frame`, ARM unwind info, assembly emulation, and ABI defaults. LSDA and personality addresses are carried in `FunctionInfo` for exception-related consumers even though most plan synthesis focuses on CFA/register recovery.

## Risks
Malformed offset fields can invalidate the whole compact unwind section, and some later reads assume earlier validation was sufficient. Encrypted sections cannot be parsed without a live process and a successful memory read. x86/x86_64 indirect stack-size encodings may require reading instruction bytes from process memory, so static-only targets may fail. The x86_64 stack-indirect mode is disabled because older clang emitted incorrect encodings. Compact encodings that delegate to DWARF return false, so callers must keep fallback ordering intact. ARM/Thumb addresses clear bit zero; forgetting that convention would miss entries.

## Test/build signals
Build coverage should include the architecture-specific register enum mappings and `UnwindPlan` APIs. Runtime signals include LLDB unwind logs reporting compact encodings and explicit errors for invalid section offsets. Practical tests should exercise Mach-O compact unwind on x86_64, i386, arm64/aarch64_32, arm/thumb, encrypted-section process reads, sentinel entries, LSDA/personality lookup, and fallback to DWARF for DWARF-mode encodings.
