# Research: sources/llvm-project/lld/test/MachO/objc-relative-method-lists-simple-x86.s

## Purpose
Validates explicit relative method lists on x86_64 and compares them with traditional absolute method-list output. The file is a lit-style regression test for x86_64 ObjC relative method-list conversion.

## Important APIs/Data Structures
`-objc_relative_method_lists`, `-no_objc_relative_method_lists`, `-dead_strip`, ObjC method list metadata, and `llvm-objdump --objc-meta-data`. Source-local sections include `__TEXT,__text,regular,pure_instructions`, `__DATA,__objc_data`, `__TEXT,__objc_classname,cstring_literals`, `__TEXT,__objc_methname,cstring_literals`, `__TEXT,__objc_methtype,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_classlist,regular,no_dead_strip`, `__DATA,__objc_imageinfo,regular,no_dead_strip`. Source-local symbols/directives include `_OBJC_CLASS_$_MyClass`, `_OBJC_METACLASS_$_MyClass`, `__objc_empty_cache`.

## Control Flow
The test assembles a simple root class, links dylibs with relative lists, relative lists plus dead strip, and no relative lists, then checks method list record formats.
The RUN pipeline has 8 command lines; it starts with `rm -rf %t; split-file %s %t && cd %t` and finishes with `llvm-objdump --macho --objc-meta-data rel_dylib.dylib  | FileCheck %s --check-prefix=CHK_NO_REL`.

## Dependencies
Requires x86, excludes an ARM Linux target pattern, and uses `llvm-mc`, `%no-lsystem-lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; UNSUPPORTED: target=arm{{.*}}-unknown-linux-gnueabihf; tools: `llvm-mc`, `%no-lsystem-lld`, `llvm-objdump`, `FileCheck`; split-file members: `objc-macros.s`, `simple_class.s`.

## Integration Points
Touches architecture-dependent ObjC method-list encoding and dead-strip interaction in lld/MachO.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Relative offsets are easy to compute from the wrong base or leave alive/dead metadata mismatched after stripping.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CHK_REL` and `CHK_NO_REL` compare objdump metadata for relative-offset versus pointer-based method entries.
Additional signals: check prefixes: `CHK_NO_REL`, `CHK_REL`; sample expected output: `REQUIRES: x86`; `UNSUPPORTED: target=arm{{.*}}-unknown-linux-gnueabihf`; `RUN: rm -rf %t; split-file %s %t && cd %t`.
