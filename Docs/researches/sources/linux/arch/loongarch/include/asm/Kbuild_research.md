# Research: sources/linux/arch/loongarch/include/asm/Kbuild

## Purpose
This file controls header export and generation behavior for LoongArch architecture headers. It tells Kbuild which `asm/` headers should be visible to user space or require special handling during header installation.

## Important APIs/Data Structures
The important interfaces are the Kbuild header lists and generated-header declarations contained here. These variables determine how the architecture header set is packaged.

## Control Flow
There is no runtime control flow. Kbuild uses this file during header installation and dependency generation.

## Dependencies
It depends on standard architecture-header Kbuild conventions and on the existence of the headers it names. The UAPI and internal include trees both rely on consistent export choices here.

## Integration Points
This file sits between the raw `include/asm` tree and the build or header-installation machinery. The headers analyzed in this work item all live under the same subtree and are packaged according to policies like the ones defined here.

## Risks
Incorrect export lists can expose private kernel internals to user space or omit required headers from the installed set. Header-packaging regressions often surface only in external builds.

## Test/Build Signals
The direct signal is successful `headers_install` behavior and architecture builds that consume generated or exported headers correctly. External toolchain or userspace builds using installed headers provide additional validation.
