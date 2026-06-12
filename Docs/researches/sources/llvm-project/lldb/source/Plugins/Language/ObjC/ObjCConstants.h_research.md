# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/ObjCConstants.h

## Purpose
This header defines Objective-C type encoding character constants used by ObjC formatters. It provides local symbolic names for scalar, pointer, aggregate, vector, and qualifier encodings.

## Important APIs/data structures
The file contains preprocessor constants such as `_C_ID`, `_C_CLASS`, `_C_SEL`, `_C_CHR`, `_C_INT`, `_C_LNG_LNG`, `_C_FLT`, `_C_DBL`, `_C_BOOL`, `_C_PTR`, `_C_CHARPTR`, `_C_STRUCT_B`, `_C_STRUCT_E`, `_C_VECTOR`, and `_C_CONST`.

## Control flow
There is no runtime control flow. The header is a guarded constant definition file.

## Dependencies
It has no external includes. Consumers depend on these constants matching Objective-C runtime type encoding characters.

## Integration points
`Cocoa.cpp` uses these constants when decoding `NSNumber` constant integer encodings and selecting the appropriate numeric formatting path. Other ObjC formatter code can include it when it needs to compare runtime type encodings.

## Risks
Macro names are global within translation units that include the header, so collisions are possible if other headers define the same names. Incorrect constants would misdecode Objective-C type strings. The header intentionally mirrors stable Objective-C runtime encodings.

## Test/build signals
Build signal is successful inclusion in formatter files. Runtime tests that decode `NSNumber` constants of different encoded types indirectly validate the constants.
