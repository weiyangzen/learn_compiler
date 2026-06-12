# Research: sources/llvm-project/lldb/source/Utility/ArchSpec.cpp

## Purpose
`ArchSpec.cpp` implements LLDB's architecture descriptor: parsing target triples and object-file CPU encodings, classifying cores, deriving endian/address/opcode properties, and deciding whether two architecture descriptions are compatible. It is a central normalization layer between LLVM triples, Mach-O/ELF/COFF/XCOFF headers, DWARF/debugger assumptions, and user-facing architecture strings.

## Important APIs/data structures
Key data tables are `g_core_definitions`, `g_macho_arch_entries`, `g_elf_arch_entries`, `g_coff_arch_entries`, `g_xcoff_arch_entries`, and `g_arch_definitions`. The primary type is `ArchSpec`, with APIs such as `SetTriple`, `SetArchitecture`, `GetArchitectureName`, `GetTargetABI`, `GetClangTargetCPU`, `GetMachOCPUType`, `GetMachOCPUSubType`, `GetAddressByteSize`, `GetByteOrder`, `MergeFrom`, `IsMatch`, `CoreUpdated`, `UpdateCore`, `IsFullySpecifiedTriple`, and `IsAlwaysThumbInstructions`.

## Control flow
Construction initializes from an LLVM triple string/object-file encoding when supplied. Triple parsing normalizes special cases such as Mach CPU/subtype spellings, updates `m_triple`, and derives `m_core` from the static core table. Object-file parsing finds an architecture-definition table by format, maps CPU/subtype pairs to a core, and then refreshes the triple. Matching first compares exact triples and cores, then allows architecture-family compatibility depending on `MatchType`, vendor/OS/environment compatibility, and special `cores_match` rules.

## Dependencies
The file depends on `ArchSpec.h`, `LLDBLog.h`, `Log.h`, `StringList.h`, LLDB definitions, and LLVM binary-format constants for Mach-O, ELF, COFF, and XCOFF. It also uses LLVM target parsers, `llvm::Triple`, and `llvm::StringRef` utilities.

## Integration points
This file feeds target creation, platform selection, object parsing, register-context selection, disassembly, expression compilation, and completion of supported architecture names. Build systems and plugins rely on it to translate raw file-header architecture data into an `ArchSpec` that other LLDB layers understand.

## Risks
Most risk is table drift: missing or stale CPU/subtype/core mappings can make LLDB reject valid binaries or select the wrong ABI/register layout. Compatibility logic is subtle for architecture families, Thumb-only ARM cores, vendor/OS/environment wildcards, and endian variants. `MergeFrom` can silently inherit fields, so callers must distinguish unknown from intentionally unspecified data.

## Test/build signals
`CMakeLists.txt` builds this into `lldbUtility`. Useful signals are LLDB unit tests around `ArchSpec`, object-file loading tests across Mach-O/ELF/COFF/XCOFF, target-triple parsing tests, and completion tests for architecture names. Compile failures often indicate upstream LLVM enum/table changes.
