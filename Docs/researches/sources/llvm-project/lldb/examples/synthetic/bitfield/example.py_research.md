# Research: sources/llvm-project/lldb/examples/synthetic/bitfield/example.py

## Purpose
This example is a synthetic child provider for the sample `MaskedData` C++ class. It demonstrates exposing reordered fields, friendly enum text, and a computed `apply()` child in LLDB.

## Important APIs and Data Structures
`MaskedData_SyntheticChildrenProvider` implements `num_children`, `has_children`, `get_child_index`, `get_child_at_index`, and `update`. It exposes four children: `value`, `operator`, `mask`, and computed `apply()`.

## Control Flow
LLDB constructs the provider with a `MaskedData` `SBValue`. Child index lookup maps display names to fixed indexes. `get_child_at_index` returns real children for `value` and `mask`, converts the `oper` enum to a string child, and computes the masked result by applying AND, OR, XOR, NAND, or NOR logic.

## Dependencies
The provider depends on LLDB `SBValue` APIs including `GetChildMemberWithName`, `GetValueAsUnsigned`, and `CreateValueFromExpression`. It is paired with `program.cpp` in the same example directory.

## Integration Points
The file is loaded with `command script import`, then registered with `type synthetic add MaskedData --python-class example.MaskedData_SyntheticChildrenProvider`. It teaches how to synthesize display-only children for C++ types.

## Risks
The operator mapping duplicates enum values from C++, so changes in the program require Python updates. `CreateValueFromExpression` is easy to understand but can be slower and more fragile than constructing `SBData` directly. Python bitwise negation requires explicit 32-bit masking, which the provider performs.

## Test/Build Signals
Build `program.cpp`, stop near the marked line, import the script, and inspect `MaskedData` instances. Expected output includes four children and computed `apply()` values matching the C++ method.
