# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValue.h

## Purpose
Defines the abstract base class and shared type system for LLDB settings and command option values.

## Important APIs/Data Structures
`OptionValue` declares the `Type` enum for all built-in value categories, dump-mask bits, pure virtual `GetType`, `DumpValue`, `ToJSON`, and `Clear`, plus default `SetValueFromString`, `DeepCopy`, completion, aggregate subvalue access, type-mask conversion, `CreateValueFromCStringForTypeMask`, typed `GetAs*` downcasts, generic `GetValueAs<T>`/`SetValueAs`, parent links, value-changed callbacks, `OptionWasSet`, and `IsDefault`.

## Control Flow
Concrete subclasses implement parse, dump, JSON, reset, and clone behavior. Settings and option groups treat values polymorphically: parse strings into values, optionally navigate aggregate subvalues, dump or export them, then notify callbacks when values change. The base class centralizes type masks and typed access wrappers while delegating storage to subclasses.

## Dependencies
Depends on LLDB utility classes including `ArchSpec`, `FileSpec`, `FileSpecList`, `Status`, `Stream`, `StringList`, `UUID`, `RegularExpression`, `FormatEntity`, completion support, JSON support, private enumerations, and mutex support.

## Integration Points
This is the foundation for `OptionValueBoolean`, strings, numbers, files, dictionaries, arrays, properties, and command/settings plumbing. `Property` and `OptionValueProperties` use it as the storage abstraction for named settings.

## Risks
The `Type` enum, `ConvertTypeMaskToType`, `GetAs*`, and private typed accessors must evolve together. Threading is subtle because value access uses a mutex in the base but subclass storage may add its own locks. Callback and parent weak-pointer lifetimes can produce missed notifications or cycles if subclasses bypass the common mutation paths.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
