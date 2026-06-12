# Research: sources/llvm-project/lldb/examples/synthetic/recognizer_function/program.cpp

## Purpose
This C++ program is a target for demonstrating LLDB recognizer-function formatters. It models generated message classes whose names vary but whose structure follows common conventions.

## Important APIs and Data Structures
Base class `Message` defines placeholder `serialize` and `deserialize` methods. Derived classes `Customer` and `ProductOrder` contain internal bookkeeping fields, `_has_...` presence bits, user data fields ending in `_`, accessors, and setters.

## Control Flow
`main` creates a `Customer`, sets name and address but not age, creates a `ProductOrder`, sets product name and amount, and stops at a marked return. This gives LLDB examples with both present and absent optional fields.

## Dependencies
The file includes `<string>` and otherwise depends only on the C++ standard library. It is intended to be built with debug info.

## Integration Points
`example.py` recognizes any type deriving from `Message`, then uses the field naming and presence-bit conventions in this program to synthesize children.

## Risks
The code is deliberately simplified and not a real serializer. Renaming the base class, presence bits, or trailing-underscore fields breaks the paired formatter's structural assumptions.

## Test/Build Signals
Compile with debug info, run under LLDB, stop at `return 0`, and apply the recognizer formatter. `Customer` should show name/address but not age; `ProductOrder` should show both populated fields.
