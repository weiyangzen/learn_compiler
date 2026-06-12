# Research: sources/llvm-project/lld/MachO/ObjC.h

## Purpose
`ObjC.h` declares the Mach-O Objective-C support interface and centralizes symbol-name prefixes used by Objective-C metadata parsing, checking, and category merging.

## Important APIs/Data Structures
The `objc::symbol_names` namespace defines prefixes for Objective-C classes, metaclasses, exception types, ivars, instance/class method lists, property lists, categories, category method/protocol lists, and Swift Objective-C category/class symbols. Public functions are `objc::checkCategories()`, `objc::mergeCategories()`, `objc::doCleanup()`, and top-level `hasObjCSection(llvm::MemoryBufferRef)`.

## Control Flow
The header exposes three phases: detection (`hasObjCSection`), validation (`checkCategories`), and transformation (`mergeCategories`), plus cleanup of generated category-merge data. Actual control flow is implemented in `ObjC.cpp`.

## Dependencies
The only include is LLVM `MemoryBuffer`, needed for Objective-C section detection on raw input buffers. The rest of the interface is string constants and no-argument global-state functions.

## Integration Points
The driver and archive-loading logic can use `hasObjCSection` for Objective-C-specific loading behavior. The main Mach-O link pipeline calls `checkCategories` and `mergeCategories` when configured. Symbol-name constants are consumed by dylib TBD symbol generation in `InputFiles.cpp` and by Objective-C metadata parsing in `ObjC.cpp`.

## Risks
The symbol prefixes encode ABI assumptions. Misspelled or incomplete prefixes can cause missed symbols, wrong category association, or incompatible generated metadata. The no-argument functions operate on global linker state, so invocation order is implicit and important. `doCleanup` must be called only after generated data is no longer needed.

## Test/Build Signals
Build coverage catches declaration drift. Behavioral tests should exercise Objective-C archive loading, class/category symbol recognition, category checking, category merging, and cleanup-sensitive repeated links if supported. No build or tests were run for this research report.
