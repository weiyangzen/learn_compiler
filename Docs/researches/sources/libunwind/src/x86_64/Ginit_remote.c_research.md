# Research: sources/libunwind/src/x86_64/Ginit_remote.c

## Purpose
Initializes a remote x86_64 unwind cursor and binds it to an address space plus accessor argument.

## Important APIs/Data Structures
`unw_init_remote()`, `tdep_init_done`, `tdep_init()`, `dwarf_build_as_arg()`, `common_init()`.

## Control Flow
Rejects the call in `UNW_LOCAL_ONLY` builds. Otherwise lazily initializes target state, stores `as` and `as_arg`, wraps local address-space arguments through `dwarf_build_as_arg(..., 0)`, and finishes cursor setup with `common_init(c, 0)`.

## Dependencies
Depends on [init.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/init.h), `libunwind_i.h`, and [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h).

## Integration Points
Feeds the same `struct cursor` layout consumed later by `Gstep.c`, `Gregs.c`, and `Gresume.c`. The local-only mirror is `Linit_remote.c`.

## Risks
Remote callers must provide a correct accessor set and matching `as_arg`. A bad local/remote distinction would poison later memory and register reads.

## Test/Build Signals
No dedicated test target in the listed files; coverage is indirect through unwind, trace, and resume tests that exercise remote-capable cursor setup.
