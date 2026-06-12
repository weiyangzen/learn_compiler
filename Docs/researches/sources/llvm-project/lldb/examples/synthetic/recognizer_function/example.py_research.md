# Research: sources/llvm-project/lldb/examples/synthetic/recognizer_function/example.py

## Purpose
This formatter example demonstrates LLDB recognizer functions: summary and synthetic providers are applied to types based on structural type analysis rather than exact type names.

## Important APIs and Data Structures
`is_message_type` recognizes types deriving from `Message`. `message_summary` returns a generic summary. `MessageChildProvider` analyzes children, filters internal fields, checks `_has_...` presence bits, and exposes renamed present fields.

## Control Flow
LLDB calls the recognizer with an `SBType`. If any base is named `Message`, the formatter applies. The provider scans each child in the value, skips names beginning with `_`, finds a corresponding `_has_<field>` bit, and creates a renamed `SBValue` without the trailing underscore when the field is present.

## Dependencies
The script imports `sys` and relies on LLDB Python `SBType` base queries and `SBValue` child/address/type APIs.

## Integration Points
The usage comments register the functions with `type summary add --recognizer-function` and `type synth add --recognizer-function`. It pairs with the C++ `program.cpp` in the same directory.

## Risks
The recognition rule is intentionally broad: any type with a base named exactly `Message` receives the formatter. The provider assumes generated-field conventions where public data fields end with `_` and presence bits are named `_has_<field>`.

## Test/Build Signals
Compile the paired program, import the script, add recognizer-based summary and synthetic rules, and inspect both `Customer` and `ProductOrder`. Present fields should appear and absent fields should be hidden.
