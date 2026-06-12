# Research: sources/llvm-project/lld/test/MachO/objc-relative-method-lists-simple.s

## Purpose
Checks arm64 relative method-list emission, dead-strip compatibility, explicit enable/disable flags, and platform-version default behavior. The file is a lit-style regression test for arm64 ObjC relative method-list defaults and overrides.

## Important APIs/Data Structures
`-objc_relative_method_lists`, `-no_objc_relative_method_lists`, `-platform_version macOS 10.15`, `-arch arm64`, ObjC method lists, and `llvm-objdump --objc-meta-data`. Source-local sections include `__TEXT,__text,regular,pure_instructions`, `__DATA,__objc_data`, `__TEXT,__objc_classname,cstring_literals`, `__TEXT,__objc_methname,cstring_literals`, `__TEXT,__objc_methtype,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_classlist,regular,no_dead_strip`, `__DATA,__objc_imageinfo,regular,no_dead_strip`. Source-local symbols/directives include `__objc_empty_vtable`, `_OBJC_CLASS_$_MyClass`, `_OBJC_METACLASS_$_MyClass`, `__objc_empty_cache`.

## Control Flow
The test assembles an arm64 class and links multiple dylibs: default no-lsystem behavior, dead-strip, forced traditional lists, explicit relative lists, and platform-version default no-relative behavior.
The RUN pipeline has 12 command lines; it starts with `rm -rf %t; split-file %s %t && cd %t` and finishes with `llvm-objdump --macho --objc-meta-data a64_rel_dylib.dylib  | FileCheck %s --check-prefix=CHK_NO_REL`.

## Dependencies
Requires aarch64, excludes one ARM Linux target, and uses `llvm-mc`, `%lld`/`%no-lsystem-lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; UNSUPPORTED: target=arm{{.*}}-unknown-linux-gnueabihf; tools: `llvm-mc`, `%no-lsystem-lld`, `llvm-objdump`, `FileCheck`, `%lld`; split-file members: `objc-macros.s`, `a64_simple_class.s`.

## Integration Points
Covers ObjC ABI policy selection for arm64 Mach-O plus output metadata rewriting.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Changing platform defaults can silently alter ABI; offset computation and dead-strip retention remain sensitive.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CHK_REL` and `CHK_NO_REL` FileCheck prefixes distinguish relative and traditional method-list layouts.
Additional signals: check prefixes: `CHK_NO_REL`, `CHK_REL`; sample expected output: `REQUIRES: aarch64`; `UNSUPPORTED: target=arm{{.*}}-unknown-linux-gnueabihf`; `RUN: rm -rf %t; split-file %s %t && cd %t`.
