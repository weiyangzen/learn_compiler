# Research: sources/llvm-project/lld/test/MachO/lc-build-version.s

## Purpose
This file is a Mach-O lld lit test for LC_BUILD_VERSION emission for several Apple platforms and minimum OS versions.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The relevant structures are Mach-O load commands such as `LC_BUILD_VERSION`, `LC_LOAD_DYLIB`, `LC_LINKER_OPTION`, export tries, and platform version records. Representative symbols: `_main`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `MACOS-10-14`, `MACOS-10-13`, `IOS-12-0`, `IOS-11-0`, `TVOS-12-0`, `TVOS-11-0`, `WATCHOS-5-0`, `WATCHOS-4-0`, `XROS-1-0`, `REQUIRES`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`.

## Integration Points
The file integrates command-line parsing with Mach-O load-command synthesis and object-tool inspection. It guards the ABI-visible metadata consumed by dyld, otool, objdump, and downstream Apple-platform tooling.

## Risks
Load-command tests depend on stable command ordering, exact platform-version encoding, and object-tool formatting. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 78 lines and 33 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `MACOS-10-14`, `MACOS-10-13`, `IOS-12-0`, `IOS-11-0`, `TVOS-12-0`, `TVOS-11-0`, `WATCHOS-5-0`, `WATCHOS-4-0`, `XROS-1-0`, `REQUIRES`, `RUN`, `MACOS-10-14-NEXT`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
