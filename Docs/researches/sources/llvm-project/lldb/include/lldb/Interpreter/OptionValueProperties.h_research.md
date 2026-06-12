# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValueProperties.h

## Purpose
Declares the aggregate option value that represents a named collection of LLDB properties/settings.

## Important APIs/Data Structures
`OptionValueProperties` derives from `OptionValue` and `enable_shared_from_this`, stores a collection name, `std::vector<Property>`, name-to-index map, and expected path. It implements property initialization, local-copy creation, deep copy, parsing, dump, JSON, default checks, property lookup by name/path/index, typed property accessors, subvalue get/set, apropos search, description dumping, callback installation, and templated typed get/set helpers.

## Control Flow
A property collection is initialized from `PropertyCollectionDefinition`. Settings commands parse paths into subproperties, retrieve the corresponding `Property`, and delegate mutation to the contained `OptionValue`. Dump/export traverses the collection, and local copies clone global properties for per-target or per-debugger overrides.

## Dependencies
Depends on `FormatEntity`, `UniqueCStringMap`, `OptionValue.h`, `Property.h`, and common option-value subclasses referenced through typed accessors.

## Integration Points
Central to LLDB settings: it connects named setting paths such as nested property collections to concrete `OptionValue` storage. It is also the bridge for apropos/help text and JSON settings export.

## Risks
Path verification and name-to-index consistency are critical. Deep-copy and local-copy behavior must preserve parent links, callbacks, and global/local semantics. Because it is transparent by default, dumping changes can alter settings UX. Typed helpers can silently fail if property definitions and `OptionValue::Type` drift apart.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
