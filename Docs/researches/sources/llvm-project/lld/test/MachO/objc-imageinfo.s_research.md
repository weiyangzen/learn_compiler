# Research: sources/llvm-project/lld/test/MachO/objc-imageinfo.s

## Purpose
Tests how lld accepts, rejects, and combines ObjC image info flags, Swift version bits, and malformed imageinfo sections. The file is a lit-style regression test for Merging and validation of `__objc_imageinfo` records.

## Important APIs/Data Structures
`__DATA,__objc_imageinfo`, ObjC class/category marker sections, `llvm-objdump`/`llvm-readobj` style header checks, and lld diagnostics for invalid imageinfo size/version. Source-local sections include `__DATA,__objc_imageinfo,regular,no_dead_strip`, `__DATA,__objc_imageinfo`, `__TEXT,__objc_classname,cstring_literals`, `__DATA,__objc_data`, `__DATA,__objc_const`, `__DATA,__objc_catlist,regular,no_dead_strip`. Source-local symbols/directives include None called out explicitly in this source.

## Control Flow
The test concatenates imageinfo variants with a minimal class, assembles several objects, links combinations with and without categories, and checks emitted imageinfo plus expected diagnostics for invalid records.
The RUN pipeline has 57 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `%t/swift-v2 | FileCheck %s --check-prefix=SWIFT-V2`.

## Dependencies
Requires x86 and uses `split-file`, shell `cat`, `llvm-mc`, `%lld`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `no-category-cls.s`, `with-category-cls.s`, `ignored-flags.s`, `invalid-version.s`, `invalid-size.s`, `swift-version-1.s`, `swift-version-2.s`, `foo-cls.s`.

## Integration Points
Covers ObjC file classification and the Mach-O output section that carries Objective-C runtime ABI flags.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect merging can drop Swift ABI flags, preserve ignored bits, accept malformed data, or diverge from ld64 behavior around files without real ObjC metadata.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
FileCheck prefixes validate emitted imageinfo contents and error text for invalid version or invalid section size cases.
Additional signals: check prefixes: `HAS-CAT-CLS`, `IMAGE-VERSION`, `INVALID-SIZE`, `NO-CAT-CLS`, `SWIFT-MISMATCH-12`, `SWIFT-MISMATCH-21`, `SWIFT-V1`, `SWIFT-V2`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: cat %t/no-category-cls.s   %t/foo-cls.s > %t/no-category-cls-1.s`.
