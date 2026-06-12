# Research: sources/llvm-project/lld/MachO/ObjC.cpp

## Purpose
`ObjC.cpp` implements Mach-O Objective-C metadata support for lld. It detects whether object files contain Objective-C sections, checks categories for duplicate method names, and optionally merges Objective-C categories into synthesized category or base-class metadata to reduce runtime work and support relative method-list emission.

## Important APIs/Data Structures
Public functions are `hasObjCSection`, `objc::checkCategories`, `objc::mergeCategories`, and `objc::doCleanup`. The duplicate-check path uses `ObjcCategoryChecker`, `MethodContainerKind`, `MethodContainer`, `MethodKind`, and `ObjcClass`. The merge path uses `ObjcCategoryMerger` with many internal metadata structures for category/class information, pointer-list contents, protocol lists, generated section data, and symbol/section rewrite bookkeeping. It relies heavily on `ConcatInputSection`, `Defined`, relocations, and Objective-C section/symbol-name conventions.

## Control Flow
`hasObjCSection` identifies Mach-O objects or bitcode modules that contain Objective-C metadata; bitcode uses LLVM bitcode inspection. `objc::checkCategories` scans class and category metadata, parses method lists through relocations and cstring selector names, associates categories with classes, and warns/errors about duplicate methods in related containers.

`objc::mergeCategories` constructs an `ObjcCategoryMerger`, collects and validates category data, groups categories by target class, emits replacement metadata, rewrites class/category list sections, and erases merged inputs. The merger reads category/class structures using target word size and layouts, gathers method/protocol/property pointer lists, may merge categories into a single category or into the base class, creates new symbols and synthetic input sections for generated data, updates relocations to point at new metadata, preserves non-lazy categories, and removes obsolete symbols/sections. `doCleanup` clears generated section-data storage.

## Dependencies
This file depends on `ObjC.h`, concat output sections, input files/sections, layout helpers, output segments, synthetic sections, target word-size and relocation behavior, and lld error/time tracing. It uses LLVM dense maps and bitcode reader utilities. It is tightly coupled to Objective-C ABI section names from `InputSection.h` and symbol prefixes from `ObjC.h`.

## Integration Points
The driver uses `hasObjCSection` to decide whether `-ObjC` archive behavior should load files. Category checking and merging run after object parsing and symbol resolution but before final layout/writing. Generated sections become ordinary concat input sections routed through the output pipeline. Symbol and relocation rewrites affect dead stripping, map output, and final Objective-C runtime metadata.

## Risks
Objective-C metadata parsing is pointer-width and ABI-layout sensitive. The merger assumes specific symbol naming, section names, relocation patterns, and metadata field layouts. Swift-generated Objective-C categories have special symbol prefixes. Erasing input sections and symbols is risky because stale relocations, list entries, or liveness references could remain. Non-lazy categories and duplicate selector handling are semantic edge cases. Generated section-data lifetime is managed manually and cleaned via `doCleanup`.

## Test/Build Signals
Tests should cover Objective-C section detection, archive `-ObjC` behavior, duplicate method diagnostics, category merging into categories and base classes, protocol/property/method list merging, Swift categories, non-lazy categories, relative method lists, dead stripping interactions, and symbol/relocation cleanup. No build or tests were run for this research report.
