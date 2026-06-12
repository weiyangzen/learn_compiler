# Research: sources/llvm-project/lld/include/lld/Common/Utils.h

## Purpose
Declares miscellaneous shared utilities currently focused on canonicalizing profile symbol names.

## Important APIs/Data Structures
`utils::getRootSymbol(StringRef Name)` strips unstable suffixes such as `.__uniq.*`, `.llvm.*`, and global-merge suffixes from symbol names.

## Control Flow
Balanced partitioning and profile consumers call the helper before matching profile symbols to linker symbols.

## Dependencies
Depends only on LLVM `StringRef`.

## Integration Points
Integrated with `BPSectionOrdererBase.inc` and any other profile-guided layout code needing stable symbol roots.

## Risks
Over-stripping can merge distinct symbols; under-stripping can miss profile matches and degrade layout quality.

## Test/Build Signals
Profile-guided ordering tests validate suffix handling; compilation catches declaration drift.
