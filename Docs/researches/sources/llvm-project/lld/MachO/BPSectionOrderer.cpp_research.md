# Research: sources/llvm-project/lld/MachO/BPSectionOrderer.cpp

## Purpose
Adapts LLD's generic Balanced Partitioning section orderer to Mach-O input sections. It computes section ordering for startup and compression-oriented layouts from an external profile and section content/relocation hashes.

## Important APIs and Data Structures
`BPOrdererTraits<BPOrdererMachO>` binds generic orderer traits to `macho::InputSection` and `macho::Defined`. `BPOrdererMachO` implements size, code-section detection, section naming, symbol access, linkage-name normalization, symbol metadata, and hash extraction. `runBalancedPartitioning()` is the public entry point.

## Control Flow
`runBalancedPartitioning()` walks `inputFiles`, sections, and subsections. It filters empty, final, dead, and CString sections, records candidate `InputSection`s, and maps root symbol names to section indices. The orderer then calls `computeOrder()` from `BPSectionOrdererBase.inc`. During hashing, the adapter emits 4-byte content windows, trailing bytes, and relocation-sensitive hashes that combine relocation target section, symbol kind/value, and addend.

## Dependencies
Depends on `BPSectionOrderer.h`, `InputSection.h`, `Relocations.h`, `Symbols.h`, the generic BP implementation include, stable hashing, endian utilities, and xxhash.

## Integration Points
`Driver.cpp` populates BP-related configuration options. Section-priority or layout code can consume the returned `DenseMap<const InputSection *, int>` to assign order. The adapter uses Mach-O symbol prefix conventions by stripping `_` and `l_` when building profile lookup keys.

## Risks
Candidate filtering determines which sections can be reordered; excluding final or CString sections is deliberate but can make profiles look incomplete. Relocation hash stability depends on section-to-index mapping and symbol canonicalization. Root-symbol normalization may conflate names if profile data and Mach-O prefixes are inconsistent. The TODO around `N_COLD_FUNC` means cold code is not subgrouped yet.

## Test and Build Signals
Built into `lldMachO` with the `CGData`, `ProfileData`, and BP common dependencies. Test signals include BP startup sorting, compression sort specs, profile symbol matching with Mach-O prefixes, relocation-hash-sensitive ordering, and verbose BP diagnostics.
