# Research: sources/linux/arch/loongarch/crypto/Makefile

## Purpose
This Makefile selects the LoongArch architecture-specific crypto objects based on configuration. It is the build manifest for the small crypto subtree.

## Important APIs/Data Structures
Its interfaces are Kbuild object assignments guarded by crypto config symbols. There are no runtime APIs or local data structures.

## Control Flow
Build-time conditionals decide whether the relevant crypto implementation objects are compiled and linked. The file only influences artifact selection.

## Dependencies
It depends on config symbols defined in `crypto/Kconfig` and on the existence of the referenced source files. The generic Kbuild system provides the evaluation machinery.

## Integration Points
This file connects the LoongArch crypto configuration layer to actual compiled objects in the architecture subtree. The resulting objects later integrate with the generic kernel crypto API.

## Risks
A mismatched object list or config guard can lead to missing acceleration support or unresolved symbols when the crypto subtree is enabled. Because the file is small, review may not catch omissions unless builds cover the feature.

## Test/Build Signals
The main signal is whether enabling the crypto configs results in the expected object build set. Crypto self-tests and module or builtin linkage confirm the integration path.
