# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_solaris.h

## Purpose
This header carries Solaris-specific type declarations needed by sanitizer runtime code without depending on all system headers exposing exactly the expected layouts. It is mainly a compatibility shim around runtime-linker and `dl_iterate_phdr` structures.

## Important APIs/Data Structures
`Rt_map` mirrors the OpenSolaris/Illumos runtime linker map shape, and `dl_phdr_info_test` models the Solaris 11.4 `dl_phdr_info` layout including TLS fields. There are no functions; the file is purely structural.

## Control Flow
There is no runtime control flow here. The header's role is to make later Solaris code able to reason about structure fields and runtime availability of TLS-related members.

## Dependencies
It depends on `SANITIZER_SOLARIS`, `sanitizer_internal_defs.h`, and `<link.h>`. The use of `ElfW(...)` and Solaris integer types ties it closely to the platform ABI.

## Integration Points
Other Solaris-specific sanitizer files can include this header when they need `Rt_map`-style access or to compare expected `dl_phdr_info` sizes/fields at runtime. It supports module and TLS introspection code outside this exact subset.

## Risks
These declarations are hand-maintained mirrors of system structures, so ABI drift is the main risk. If Solaris changes field layout or padding, code depending on these shapes may mis-detect capabilities.

## Test/Build Signals
The primary signal is successful Solaris compilation against the expected system headers. Runtime verification would come from any code that introspects linker maps or TLS data using these layouts.
