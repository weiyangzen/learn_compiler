# Research: sources/llvm-project/lld/test/MachO/lc-dyld-exports-trie.yaml

## Purpose
This file is a Mach-O lld lit test for compatibility with dylibs whose export trie is reached through dyld export metadata. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
YAML-described Mach-O records are materialized with `yaml2obj`, so the important structures are load commands, symbol tables, segments, sections, and encoded dyld metadata. The relevant structures are Mach-O load commands such as `LC_BUILD_VERSION`, `LC_LOAD_DYLIB`, `LC_LINKER_OPTION`, export tries, and platform version records. Representative symbols: `_main`, `_foo`, `__TEXT`, `__text`, `__LINKEDIT`. Representative sections or Mach-O names: `__TEXT`, `__text`, `__LINKEDIT`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `yaml2obj`, `obj2yaml`. Lit feature constraints include `x86`. Embedded split-file fixtures include `obj.s`, `dylib.yaml`, `!mach-o`.

## Integration Points
The file integrates command-line parsing with Mach-O load-command synthesis and object-tool inspection. It guards the ABI-visible metadata consumed by dyld, otool, objdump, and downstream Apple-platform tooling.

## Risks
Load-command tests depend on stable command ordering, exact platform-version encoding, and object-tool formatting.

## Test and Build Signals
The file contains 140 lines and 4 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from `yaml2obj` fixture materialization and Mach-O linker/object-tool behavior.
